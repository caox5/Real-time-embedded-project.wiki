### Concept and algorithm

Motion History Image (MHI) is used to calculate the movement coefficient. It is based on the binary sequence of motion regions D(x, y) from the original image sequence I(x, y) using an image-differencing, it provides the recent motion from the image. The motion history is updated as shown in Figure 1:
<p align="center"><img width="345" alt="Screenshot 2022-04-18 at 17 13 34" src="https://user-images.githubusercontent.com/50026800/163837983-59e17766-6413-4408-be72-168a17f9e1cf.png">
Figure 1</p>
The foreground is the result of background subtraction. Timestamp represents the current time (in milliseconds) or other units. where each pixel in the MHI moves the value of the fetch timestamp that occurred at that point in time. If no action is taken at that point, the value of MHI will remain unchanged. Duration represents the maximum interval in which the unit of the motion track is the same as the timestamp. Every value below the difference between timestamp and duration is set to zero. 

The more recent moving pixels are seen brighter in the MHI image. To quantity the motion of the person, we use following formula in Figure 2:
<p align="center"><img width="248" alt="Screenshot 2022-04-18 at 17 13 41" src="https://user-images.githubusercontent.com/50026800/163839004-28e5d555-a555-424d-8266-fad621a09da3.png">
Figure 2</p>



- There are three steps:
    - 1. <b>Movement coefficient analysis</b>: the camera should have the ability to distinguish whether the motion is falling or normal movement, when the value is larger than 0.8, it assumes as falling, additionally, Sudden movements or walk perpendicular also have the high movement coefficient.
    - 2. <b>Human shape analysis</b>: using an ellipse to represent a person, when a person falls, the sudden change of orientation and ratio of the major and minor axis of the ellipse would perfectly represent that person's movement. In this case, using standard deviation to calculate the value is the average amount of variability in the dataset. Therefore, when people are falling, the angle theta and axis ratio a/b will be higher than normal movement, based on tests and datasets online, if the angle theta is greater than 15 degrees and the axis ratio is larger than 0.9, it could be considered falling.
    - <p align="center"><img alt="Screenshot 2022-04-18 at 10 45 01" src="https://user-images.githubusercontent.com/50026800/163798022-d8dc20c8-7104-4151-a761-fc2b66bb44fa.jpeg"  width="650px" height="400px"></p>
    - 3. <b>Remain motionless</b>: Monitor whether the coordinates of the center point of the ellipse remain stable for several consecutive frames (calculate the mean value of the standard deviation of the x and y coordinates over a period of time), and judge whether the object moves according to this.
<br><hr>
### Flowchart

<p align="center"><img width="281" alt="Screenshot 2022-04-18 at 14 21 56" src="https://user-images.githubusercontent.com/50026800/163814397-2191315d-84c9-4374-ab4f-5fdba7030ee7.png"></p>
: