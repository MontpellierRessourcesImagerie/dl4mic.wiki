# Segmentation using UNet 2D

![results.png](http://dev.mri.cnrs.fr/attachments/download/2311/results.png)

U-Net is an encoder-decoder network architecture originally used for image segmentation, first published by [Ronneberger et al.](https://arxiv.org/abs/1505.04597). The first half of the U-Net architecture is a downsampling convolutional neural network which acts as a feature extractor from input images. The other half upsamples these results and restores an image by combining results from downsampling with the upsampled images.

**Disclaimer:**

DL4Mic (c) INSERM 2020, written by Volker Baecker.

This code has been adapted from the Zero-Cost Deep-Learning to Enhance Microscopy project. Jointly developed by the Jacquemet and Henriques laboratories. It is largely based on the papers:

[U-Net: Convolutional Networks for Biomedical Image Segmentation by Ronneberger et al. published on arXiv in 2015](https://arxiv.org/abs/1505.04597) and [U-Net: deep learning for cell counting, detection, and morphometry by Thorsten Falk et al. in Nature Methods 2019](https://www.nature.com/articles/s41592-018-0261-2). And source code found in: [https://github.com/zhixuhao/unet](https://github.com/zhixuhao/unet) by Zhixuhao

Please also cite this original paper when using or developing this code. 

![box.png](http://dev.mri.cnrs.fr/attachments/download/2310/box.png)

## Note about the displayed comparison

The thresholding approach yields objects too big because of the convolution of the gt-image with the psf of the microscope. Deconvolution could be used to get better results. The UNet-approach does not have the same problem because the network is trained with the normally unknown ground-truth. If the synthetic ground-truth would be replaced by manual segmentation of images, the resulting objects would also be too big compared to the real (unknown) objects.

## Further notes about UNet segmentation

The segmentation with UNet is not only based on the intensity and not only on one pixel. Since different features and pixels in the neighbourhood are taken into account, it is also possible to only segment specific structures, for example the borders of the objects, or filament like objects but not blob like objects.