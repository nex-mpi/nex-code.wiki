NeX is using **OpenCV** convention while NeRF and LLFF are using **OpenGL** convention.

![image](https://user-images.githubusercontent.com/1303847/119395403-a7a09980-bcfd-11eb-83a2-8d3d03ef1e9e.png)

( Graphic taken from [What are the coordinates?](https://medium.com/comerge/what-are-the-coordinates-225f1ec0dd78) )

# How to convert from NeRF (OpenGL) pose to NeX (Ours)

The orange point show below is the same point.  However, the different conventions make the value different. 

For OpenCV to OpenGL, we have to Flip the axis.

The orange point in OpenCV [x,y,z] become [x,-y,-z] in OpenGL convention.

![image](https://user-images.githubusercontent.com/1303847/119397343-31516680-bd00-11eb-91b6-c2dc89fdcc61.png)




We can multiply this 3x3 matrix to convert the coordinate of the point between OpenCV and OpenGL convention

![image](https://user-images.githubusercontent.com/1303847/119397910-00256600-bd01-11eb-8b7a-f670c352ec53.png)

Let's R be a 3x3 rotation matrix such that 

![image](https://user-images.githubusercontent.com/1303847/119398271-89d53380-bd01-11eb-81b3-eefb09f10c37.png)


We will do these following step:

1. Convert the point [x,y,z] into OpenGL coordinate 
2. Rotate (Apply) in OpenGL coordinate with the rotation matrix
3. Convert the point  into OpenCV coordinate


![image](https://user-images.githubusercontent.com/1303847/119399105-afaf0800-bd02-11eb-802e-3f2315996282.png)


Let's do step by step multiplication.

![image](https://user-images.githubusercontent.com/1303847/119399760-7b881700-bd03-11eb-9853-8cf275d8bda7.png)

Here you get the line 324-325

https://github.com/nex-mpi/nex-code/blob/eeff38c712ac9a665f09d7c2a3fdf48ae83f4693/utils/sfm_utils.py#L324-L325

For line 323, you just flip the y-axis and z-axis of the camera center. 

https://github.com/nex-mpi/nex-code/blob/eeff38c712ac9a665f09d7c2a3fdf48ae83f4693/utils/sfm_utils.py#L323




