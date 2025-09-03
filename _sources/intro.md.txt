# Multiprocessing
 
This is a quick guide to how I used multiprocessing in **Python** and how to avoid CPU cores reaching dangerous temperatures.  
This code is meant to run tasks in parallel—for example, to run a `for` loop but process 10 cycles at a time instead of one by one.  
You only need the standard-library module **`multiprocessing`** and the `Pool` class.  
`multiprocessing.Pool` creates a group of worker processes that can run tasks in parallel, automatically distributing work across available CPU cores.  
The pool calls a function defined in another file and divides the work among the workers, in this case I am using 10 of the 14 cores (defined in the num_processors variable).

```python
import os

os.environ["OMP_NUM_THREADS"] = "1"
os.environ["MKL_NUM_THREADS"] = "1"
os.environ["OPENBLAS_NUM_THREADS"] = "1"
os.environ["NUMEXPR_NUM_THREADS"] = "1"


from multiprocessing import Pool
import HexFunc
if __name__ ==  '__main__': 
 num_processors = 10
 jobs = list(range(Start, End, Step))   
 total = len(jobs)
 print("Start")
 with Pool(processes=num_processors) as p:
    for nums,result in enumerate(p.imap_unordered(FileName.FunctionName,jobs),start = 1      
    ):
        print(f"{nums}/{total}: Finished {result}", flush = True)
```

The function used by `multiprocessing.Pool` looks like the one below. In a **separate file** (this is not the only approach, but it’s what I used), create a function with a parameter that changes each cycle (or not, if you just need to run the same code many times). You can optionally return a value—for example, I returned the elapsed time of each cycle.

```python
def FunctionName(i):
#Action 1
#Action 2 using i
return #Optional
```
While the code is running, monitor core temperatures to see if they approach the thermal limit.
If they do (like in the image shown below, where one core is at 100 °C and others are close), and you want to prevent overheating, follow the steps below.
**Important**: After applying these changes, the processors may run a bit slower, so tasks could take longer to complete—keep this trade-off in mind.
```{image} _static/HotCores.png
:alt: FigHC
:width: 100%
:class: centered
```

1. Open the **Control Panel** and click **System and Security**.

```{image} _static/I1.png
:alt: Fig1
:width: 100%
:class: centered
```

2. Click **Power Options**.

```{image} _static/I2.png
:alt: Fig2
:width: 100%
:class: centered
```

3. Click **Change plan settings**.

```{image} _static/I3.png
:alt: Fig3
:width: 100%
:class: centered
```

4. Click **Change advanced power settings**.

```{image} _static/I4.png
:alt: Fig4
:width: 100%
:class: centered
```

5. In the new window, click the **plus** next to **Processor power management**.

```{image} _static/I5.png
:alt: Fig5
:width: 50%
:class: centered
```

6. Click the **plus** next to **Processor performance boost mode**.  
   If this option does **not** appear, see the section **“Enabling processor performance boost mode editor”**.

```{image} _static/I6.png
:alt: Fig6
:width: 50%
:class: centered
```

7. In **Processor performance boost mode** there are two options, which are usually set to **Aggressive** by default.

```{image} _static/I7.png
:alt: Fig7
:width: 50%
:class: centered
```

8. Change both to **Disabled**, or at least disable the one used when running cores in parallel.

```{image} _static/I8.png
:alt: Fig8
:width: 50%
:class: centered
```

9. Click **Apply**. Now the cores shouldn't reach dangerous temperature when running in parallel

```{image} _static/I9.png
:alt: Fig9
:width: 50%
:class: centered
```

# Enabling processor performance boost mode editor

1. If, under **Processor power management**, you only see two options, follow these steps to enable the missing setting.  
   (These steps come from the YouTube video listed in **Sources**.)

```{image} _static/I14.png
:alt: Fig14
:width: 50%
:class: centered
```

2. Open the **Registry Editor** and paste this path in the address bar:

```
Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Power\PowerSettings\54533251-82be-4824-96c1-47b60b740d00\be337238-0d82-4146-a960-4f3749d470c7
```

```{image} _static/I10.png
:alt: Fig10
:width: 100%
:class: centered
```

3. You should now see the screen shown below. Right-click **Attributes** and choose **Modify**.

```{image} _static/I11.png
:alt: Fig11
:width: 100%
:class: centered
```

4. By default, **Value data** is `1`. Change it to `0` or `2` (in my case, `2` worked) and click **OK**.

```{image} _static/I12.png
:alt: Fig12
:width: 100%
:class: centered
```

5. If everything worked correctly, the new number appears at the end of the **Attributes** line.  
   Close the Control Panel and repeat the steps to reach **Processor power management** again.

```{image} _static/I13.png
:alt: Fig13
:width: 100%
:class: centered
```

# Sources

```{grid} 1 2 2 2
:gutter: 2
```

```{grid-item-card} Multiprocessing Explanation
:icon: octicons-globe-24
:link: https://medium.com/@grvsinghal/speed-up-your-python-code-using-multiprocessing-on-windows-and-jupyter-or-ipython-2714b49d6fac
:link-type: url
:target: _blank

Multiprocessing in Python on Windows and Jupyter/IPython — Making it work
```

```{grid-item-card} Hot cores solution
:icon: octicons-video-24
:link: https://www.youtube.com/watch?v=iWBVtXPfTB0
:link-type: url
:target: _blank

Disable CPU Turbo Boost Windows 11
```
