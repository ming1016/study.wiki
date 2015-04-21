# 相机原理
## 感光度(ISO)
ISO也叫胶卷速度，衡量图像传感器对光的敏感程度。亮的时候需要的ISO就越小，暗的时候相反ISO就高噪点会多。

## 光圈
光圈用来衡量到达图像感应器的光所通过的通孔大小。iPhone6的光圈值是f/2.2，2.2就是表示镜头焦距和光圈的有效直径比例。

## 对焦
将离相机一定范围内物体渲染清晰，太近太远会模糊这种情况叫做失焦。

# 保存获取文件
关于Core Image处理RAW格式可以参考CoreImage/CIRAWFilter.h，以及WWDC上的讲座WWDC 2014 session 514 <https://developer.apple.com/videos/wwdc/2014/#514>

## 如何处理图像数据
处理位图的类是UIImage，CGImage(Core Graphics)和CIImage(Core Image)。从NSData得到UIImage使用imageWithContentsOfFiles:方法。

## 从相机获得图像
* 相比较UIImagePickerController使用AVFoundation能够直接访问相机，提供完全的操作权，比如用编程方式更改硬件参数，或者操纵实时预览图。
* 先创建AVCaptureStillImageOutput对象，使用captureStillImageAsynchronouslyFromConnection: completionHandler: 方法。
* 使用AVCaptureStillImageOutput中的类方法jpegStillImageNSDataRepresentation:将其转换成NSData对象，接着用imageWithData:得到一个UIImage
* 过程中可以调节很多参数例如曝光，聚焦，光补偿，闪光灯，ISO等。所有这些设置都会被应用到一个AVCaptureDevice里。

### AVFoundation相关类
可以通过以下类访问来自相机设备原始数据并控制他们的组件。
* AVCaptureDevice：控制硬件特性，比如镜头位置，曝光，闪光灯
* AVCaptureDeviceInput：设备数据
* AVCaptureOutput：抽象类包括了三种静态图片捕捉类
** AVCaptureStillImageOutput

## 操作图像
```objective-c
//将两个图片拼接，并在图片上加个区域强调
-(UIImage*)composeStereogramLeft:(UIImage *)leftImage right:(UIImage *)rightImage
{
     float w = leftImage.size.width;
     float h = leftImage.size.height;
     UIGraphicsBeginImageContext(CGSizeMake(w * 2.0, h + 32.0));
     [leftImage drawAtPoint:CGPointMake(0.0, 32.0)];
     [rightImage drawAtPoint:CGPointMake(w, 32.0)];
     float leftCircleX = (w / 2.0) - 8.0;
     float rightCircleX = leftCircleX + w;
     float circleY = 8.0;
     [[UIColor blackColor] setFill];
     UIRectFill(CGRectMake(0.0, 0.0, w * 2.0, 32.0));

     [[UIColor whiteColor] setFill];
     CGRect leftRect = CGRectMake(leftCircleX, circleY, 16.0, 16.0);
     CGRect rightRect = CGRectMake(rightCircleX, circleY, 16.0, 16.0);
     UIBezierPath *path = [UIBezierPath bezierPathWithOvalInRect:leftRect];
     [path appendPath:[UIBezierPath bezierPathWithOvalInRect:rightRect]];
     [path fill];
     UIImage *savedImg = UIGraphicsGetImageFromCurrentImageContext();
     UIGraphicsEndImageContext();
     return savedImg;
}

//使用CGBitmapContextCreate创建位图绘制环境，然后可以遍历位图获得各个颜色通道值，维持一张图片中的绿色和蓝色的原值，然后将蓝色和绿色的值按一定方式计算后赋值给另一张图片的红色值。
//可以访问实际像素的所有信息，做任何处理，不过Core Image也会提供一些滤镜方便使用。
UInt8 *rightPtr = rightBitmap;
UInt8 *leftPtr = leftBitmap;
UInt8 r1, g1, b1;
UInt8 r2, g2, b2;
UInt8 ra, ga, ba;

for (NSUInteger idx = 0; idx < bitmapByteCount; idx += 4) {
     r1 = rightPtr[0]; g1 = rightPtr[1]; b1 = rightPtr[2];
     r2 = leftPtr[0]; g2 = leftPtr[1]; b2 = leftPtr[2];

     // r1/g1/b1 右侧图像，用于计算合并值
     // r2/g2/b2 左侧图像，用于被合并值赋值
     // ra/ga/ba 合并后的像素

     ra = 0.7 * g1 + 0.3 * b1;
     ga = b2;
     ba = b2;

     leftPtr[0] = ra;
     leftPtr[1] = ga;
     leftPtr[2] = ba;
     rightPtr += 4; // 指向下一个像素 (4字节, 包括透明度 alpha 值)
     leftPtr += 4;
}

CGImageRef composedImage = CGBitmapContextCreateImage(_leftContext);
UIImage *retval = [UIImage imageWithCGImage:composedImage];
CGImageRelease(composedImage);
return retval;
```

## 元数据
存储图像信息的标准格式是Exif（可交换图像文件格式）。通常会保存照相时间日期，快门速度和光圈，设备支持还会包括GPS坐标。可以使用CGImageSourceCopyPropertiesAtIndex方法访问Exif信息。

