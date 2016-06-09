#How to use UDDrive
As UDDrive is a framework to enable each one of us to use it to suit their projects and to achieve success in their prototyping stage. This simple example we will teach 2 method in how to control the car  
1. using hand gesture.  
2. using the Ipad build in gyroscope.  

##Method 1: Hand Gesture

###Let start by understanding the working principle of UDDrive as Server.
The UDDrive create a TCP connection which wait for any client to connected(Future Upgrade user-name and password). As for the current version of the UDDrive V0.0.1, the data which send by the client should follow this format. 

***
**Data Format For client**
`ID=[numberOfID]:MC:[speedData]:[steeringData]\n`

The data from the client is then passed to the MainDataAnalyser class then extracted into single useful data to be manipulated. The dataSeparator":" and idSeparator"=" can be changed according to the norm of your project in the MainDataAnalyser constructor. This enable a greater flexibility on each of us to follow what they think its right. Warning this might cause dependency error if these two things are not standardised especially if UDDrive is  been used in a bigger scale project.It is advised to standardised these separators to avoid errors.

**MainDataAnalyse Contructor**
`public MainDataAnalyser(String dataSeparator,String idSeparator,int idPosition,
            int commandPosition,int speedPosition,int steeringPosition,
            boolean isSplitEqualConnector, int finalDataArrayBlock)`

##Method 2: Gyroscope