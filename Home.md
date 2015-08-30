Welcome to the Super_Resolution wiki!

## Feature Engineering:
  * For each pixel, compute in original size and half size scale. For each scale, consider 5*5 patch neighbors, calculate one-order and two-order derivatives within patch, calculate one-order and two-order derivatives within 4 neighbor patches, two color channel values, calculate Y channel values and dynamic range. 
  * Total number of features: 2 * (5*5 + 5 + 2 +2 + 4*5) = 108
  * Total number of instances: 5[no. of images] * 2000*4000[resolution] = 40M

## Performance:
![](https://github.com/dongnanzhy/Super_Resolution/blob/master/Performance.png)