**Color code**

* 252 102 101 #FC6665
* 15 127 254 #0F7FFE
* 102 102 102 #666666
* 254 254 10 #FEFE0A

**File name**

    import os
    a = os.listdir(".")
    for i in a:
    if 'PARCHG.' in i:
        i2 = i.replace('.','-')
    print i, i2
    os.system("mv " + i + ' '  + i2)