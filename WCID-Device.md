# 什么是WCID免驱动设备?
WCID是(Windows Compatible ID)的简称，具备WCID的USB设备在插入Windows电脑上时，Windows会自动为其安装驱动程序。就像键盘、鼠标、U盘这类的设备一样，插上之后就能使用，不需要手动安装驱动程序。CDC串口类设备在Windows上有通用的usbser驱动程序，但是这类设备还需要一个inf文件将设备的VID和PID和驱动对应起来。而具备WCID的设备，不需要编写inf文件就能够在Windows上正确安装并使用。



通常情况下在Windows上使用自定义的USB设备需要驱动程序，驱动程序的开发需要专用的工具和环境。驱动的环境配置让很多开发者望而却步，无论是Windows官方还是社区，都提供了免于开发驱动的技术。Windows官方有WDF，社区有libusb，他们都提供了一个通用的USB设备驱动，然后提供应用层的API接口来访问USB设备。这样的技术大大降低设备驱动开发的难度。使用这些通用驱动还需要一个步骤，就是编写inf文件。通过inf文件将设备的VID/PID与这些驱动建立关联。有没有可能像键盘鼠标U盘这样的设备，直接插上就能被系统识别，直接在应用层使用呢。Windows提供了WCID（Windows Compatible ID）来进行设备定义，满足WCID要求的设备，可以不用再编写inf文件，真正做到即插即用。



## 参考文档

* https://github.com/pbatard/libwdi/wiki/WCID-Devices
