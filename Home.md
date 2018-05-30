
# THIS WIKI IS A WORK IN PROGRESS
Welcome to the BrightSolarModel wiki!

The SDSIG could in theory have a house completely unobscurred  by cloud despite a very high cloud cover. Consider the radical possibility that there is 99% cloud cover, and the remaining 1% clear sky is always between the sun and one of the houses within the spatial domain. Whilst not likely to happen within the code, it highlights the outcome that, just because the sky is 80% clouded, this does not mean that all the houses must also experience 80%, so long as the overall spatial domain statistic is clouse to 80%.

It IS possible however, that the cloud field production strategy of grid sampling to derive the overall cloud cover is too sparse. It is sparse to save time and there was not real evidence that the accuracy depletes too often. However, should the user be concerned. They should increase the sampling resolution in the ProduceCloudFields, and perhaps increase the number_of_clouds. The reason for the low quality versions provided is that they must be small files in order to upload to github.

I had to make a rather cut-back version of the cloud fields (these are the clouds that pass over the spatial domain during an hour). The method currently employed uses a grid point sampling of the cloud field to determine its cloud coverage. This is quite coarse and should be increased.

It takes a while to produce the cloud fields. I would first find out what your upper cloud speed is, then configure the settings in SettingsForSDSIG (adjust u_range, maybe increase number of samples).
In ProduceVectorCloudFIeldsSamples, increase xres and yres at lines 135ish. Perhaps 50 would be a good mesh resolution.
