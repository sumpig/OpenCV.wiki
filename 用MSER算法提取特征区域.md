<br>

最大稳定外部区域（MSER）算法关注的是在水淹过程中的某段时间内，保持相对稳定的盆地。

初始化 **cv::MSER** 类的实例可以通过 **create** 方法创建:

```c++
// 基本的 MSER 检测器
cv::Ptr<cv::MSER> ptrMSER = cv::MSER::create(
        5, // 局部检测时使用的增量值
        200, // 允许的最小面积
        2000); // 允许的最大面积
```

可以通过调用 **detectRegions** 方法来获得 MSER，指定输入图像和一个相关的输出数据结构

第一个是区域的容器，每个区域用组成它的像素点表示；第二个是矩形的容器，每个矩形包围一个区域。

```c++
// 点集的容器
std::vector<std::vector<cv::Point>> points;

// 矩形的容器
std::vector<cv::Rect> rects;

// 检测MSER 特征
ptrMSER->detectRegions(image, points, rects);
```

创建一个空白图像，在图像上用不同的颜色显示检测到的区域（颜色是随机选择的）。

```c++
// 创建白色图像
cv::Mat output(image.size(), CV_8UC3);
output = cv::Scalar(255, 255, 255);

// OpenCV 随机数生成器
cv::RNG rng;

// 针对每个检测到的特征区域，在彩色区域显示MSER
// 反向排序，先显示较大的MSER
for (std::vector<std::vector<cv::Point>>::reverse_iterator it = points.rbegin();
    it != points.rend(); ++it) {

    // 生成随机颜色
    cv::Vec3b c(rng.uniform(0, 254), rng.uniform(0, 254), rng.uniform(0, 254));

    // 针对MSER 集合中的每个点
    for (std::vector<cv::Point>::iterator itPts = it->begin();

        itPts != it->end(); ++itPts) {
    
        // 不重写MSER 的像素
        if (output.at<cv::Vec3b>(*itPts)[0] == 255) {
            output.at<cv::Vec3b>(*itPts) = c;
        }
    }
}
```

通过这种方法能从图片中提取到一些有意义的区域。

### 原理

MSER 的原理与分水岭算法相同，即高度为0~255，逐渐淹没图像。随着水位的升高，颜色较黑并且边界陡峭的区域会形成盆地 ，并且在一段时间内有相对稳定的形状（用水位表示颜色，水位高低代表了像素值的强度）。这些稳定的盆地就是MSER。

检测它们的方法是，观察每个水位连通的区域（即盆地）并测量它们的稳定性。测量稳定性的方法是：计算区域的当前面积以及该区域原先的面积（比当前水位低一个特定值的时候），并比较这两个面积。如果相对变化达到局部最小值，就认为这个区域是 MSER。

增量值将作为 cv::MSER 类构造函数的第一个参数，默认值为5。另外要注意，区域面积必须在预定义的范围内。构造函数中后面两个参数就是允许的最小和最大区域尺寸。另外必须确保 MSER 是稳定的（第四个参数），即形状的相对变化必须足够小。

MSER 检测器首先输出一个包含像素集的容器，每个像素集构成一个区域。因为我们需要找出整个区域的位置，而不是里面的单个像素，所以通常用包含了被检测区域的几何形状表示一个MSER。

检测过程中输出的第二项是一系列矩形，画出所有矩形就能表示检测的结果。但是这样会画出许多矩形，使结果很不直观（区域之间还会互相包含，结果更加混乱）。这个例子主要想检测出大楼中的窗户，因此要提取出所有包含垂直矩形的区域。实现方法是将每个矩形的面积与检测到的对应区域进行比较，如果两者一致（这里用的判断标准是两者比例超过0.6），那么它就是一个MSER。测试代码如下所示：

```c++
// 提取并显示矩形的MSER
std::vector<cv::Rect>::iterator itr = rects.begin();
std::vector<std::vector<cv::Point> >::iterator itp = points.begin();

for (; itr != rects.end(); ++itr, ++itp) {
    // 检查两者比例
    if (static_cast<double>(itp->size()) / itr->area() > 0.6)
        cv::rectangle(image, *itr, cv::Scalar(255), 2);
}
```