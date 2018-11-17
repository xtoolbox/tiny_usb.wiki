# 什么是WCID免驱动设备?
WCID是(Windows Compatible ID)的简称，具备WCID的USB设备在插入Windows电脑上时，Windows会自动为其安装驱动程序。就像键盘、鼠标、U盘这类的设备一样，插上之后就能使用，不需要手动安装驱动程序。CDC串口类设备在Windows上有通用的usbser驱动程序，但是这类设备还需要一个inf文件将设备的VID和PID和驱动对应起来。而具备WCID的设备，不需要编写inf文件就能够在Windows上正确安装并使用。

# 由繁至简的驱动开发

1. 在Windows上使用自定义的USB设备，需要开发驱动程序，驱动程序的开发需要专用的工具和环境。驱动的环境配置以及开发的难度，让很多开发者望而却步。一个典型的驱动包含后缀为sys的文件，一个inf文件将硬件设备ID与驱动程序关联起来，还有一些配置需要的动态库和其他文件。
2. 对于USB设备，核心操作就是标准的设备请求和对端点进行读写，如果能够写一个通用的驱动将这些通用操作封装起来，并提供应用层的接口，就不需要再写内核驱动了。基于这样的想法，诞生了libusb和WinUSB这样的通用驱动。libusb由社区维护，适用于Windows、Linux多种平台，并提供统一的接口。WinUSB由微软官方提供，预装在操作系统中。这样只需要针对不同的USB设备，只需要开发相应的应用层程序就能使用了。设备和驱动由inf文件进行关联。例如CDC串口类设备，支持WinUSB的STLink调试器，这类设备只需要一个inf文件，就能正确安装并使用了。
3. 更进一步，有没有可能连inf也不需要呢。就像HID设备那样，真正的即插即用。微软的WCID提供了这样的解决方案：为一类设备提供通用的驱动，这类设备不再以VID，PID进行匹配，而是以MS_COMP_xxxx进行匹配，凡是能识别为MS_COMP_xxxx的设备就能自动进行驱动安装，不需要inf文件，真正的即插即用。

# WCID设备驱动识别与安装

支持WCID的设备ID以MS_COMP_xxxx进行驱动匹配，而不是通常的VID和PID，如果驱动程序inf文件中的设备ID项包含有对应的MS_COMP_xxxx，则为这样的设备安装对应的驱动。

## 驱动端

以WinUSB设备为例而言，其inf文件中包含了名为MS_COMP_WINUSB的设备ID，插入的USB设备如果也被识别为MS_COMP_WINUSB则会为其安装WinUSB驱动。

## 设备端

设备端为了支持WCID，需要将设备描述为支持USB2.0，即将设备描述符中的bcdUSBVersion字段设置为0x200。响应序号为0xee的字符描述符请求，字符内容为

无论是Windows官方还是社区，都提供了免于开发驱动的技术。Windows官方有WDF，社区有libusb，他们都提供了一个通用的USB设备驱动，然后提供应用层的API接口来访问USB设备。这样的技术大大降低设备驱动开发的难度。使用这些通用驱动还需要一个步骤，就是编写inf文件。通过inf文件将设备的VID/PID与这些驱动建立关联。有没有可能像键盘鼠标U盘这样的设备，直接插上就能被系统识别，直接在应用层使用呢。Windows提供了WCID（Windows Compatible ID）来进行设备定义，满足WCID要求的设备，可以不用再编写inf文件，真正做到即插即用。



## 参考文档

* https://github.com/pbatard/libwdi/wiki/WCID-Devices
