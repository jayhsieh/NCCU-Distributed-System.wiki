// ===============================================================================================
// 功能描述:				求有約束條件下n維極值的單純形法
// input: d				計算初始單純形的變數
//        n				問題的維數
//        m				函數約束條件的個數
//        a[n]			常量約束條件中x的下界
//        b[n]			常量約束條件中x的上界
//		  alf			反射係數，一般取1.3
//        x[(2*n)*n]	返回最後單純形的2n個頂點座標
//        fx[2n]		返回最後的單純形的2n個頂點上的目標函數值
//	      xopt[n+1]		輸入一個單純形的初始結點，前n個分量返回極小值的n個座標，最後一個分量返回極小值
//        tolerance		控制精度要求
//		  itermax		最大疊代次數
// output:	itermax		最大疊代次數
//
// 日期: 20190722
// 作者: Jay Hsieh
// ===============================================================================================

#include<stdio.h>
#include<stdlib.h>
#include<math.h>
#define TINY 1.0e-7

int simp2(double d, int n, int m, double* a, double* b, double alf, double* x, double* fx, double* xopt, double tolerance, int itermax) {

}