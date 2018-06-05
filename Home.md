Welcome to the linux-l4t-4.4 wiki!

This is a master repository for Linux Kernel for Tegra that has different branches for different CSI peripherals. It is work in progress. Only some of them are tested on the [Jetson TX2 Developer Kit](https://www.nvidia.co.uk/buy/embedded/jetson-tx2-dev-kit/).

1. [CA378-AOIS](https://www.centuryarks.com/products/sensor/cm)
   * **l4t-r28.1** : working
   * **l4t-r28.2-rc** : working
2. [HDMI2CSI](http://www.pender.ch/products_zhaw.shtml)
   * **l4t-r28.1** : working
   * **l4t-r28.2** : does not compile
   * **l4t-r28.2-rc** : not working
3. [LI-JETSON-KIT-IMX274M12(-D/-T)](https://leopardimaging.com/product/li-jetson-kit-imx274m12-x/)
   * **l4t-r28.1** : working
   * **l4t-r28.2** : working (untested)
4. Merged branch `li-imx274_ca378_hdmi2csi` has support for all devices above. However, the DTB needs to be compiled separately per CSI device by switching the following "hardware" submodules to their corresponding branch. **28.1 only**
   * hardware/nvidia/platform/t18x/common
   * hardware/nvidia/platform/t18x/quill
   * hardware/nvidia/platform/t210/jetson