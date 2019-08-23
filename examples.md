### GrabCut 分割图像

```c++
int main() 
{
	cv::Mat image = cv::imread("H:\\opencv_c++\\boldt.jpg");
	if (image.empty())
		return 0;

	cv::Rect rectangle(5, 70, 260, 120);
	cv::Mat result, bgModel, fgModel; 

	// GrabCut 分割算法
	cv::grabCut(image, // 输入
		result,          // 分割结果
		rectangle,       // 前景区域
		bgModel, fgModel,// 模型存储 
		5,               // 迭代次数
		cv::GC_INIT_WITH_RECT); // 矩形方法

	cv::compare(result, cv::GC_PR_FGD, result, cv::CMP_EQ);

	// 生成输出图像
	cv::Mat foreground(image.size(), CV_8UC3, cv::Scalar(255, 255, 255));
	image.copyTo(foreground, result); 

	cv::namedWindow("result");
	cv::imshow("result", foreground);
	cv::waitKey(0);

	return 0;
}
```

![original](https://github.com/sumpig/OpenCV/blob/master/%E5%AE%9E%E7%94%A8%E6%A1%88%E4%BE%8B/pictures/original1.png)
![result](https://github.com/sumpig/OpenCV/blob/master/%E5%AE%9E%E7%94%A8%E6%A1%88%E4%BE%8B/pictures/result1.png)
![foreground](https://github.com/sumpig/OpenCV/blob/master/%E5%AE%9E%E7%94%A8%E6%A1%88%E4%BE%8B/pictures/foreground1.png)