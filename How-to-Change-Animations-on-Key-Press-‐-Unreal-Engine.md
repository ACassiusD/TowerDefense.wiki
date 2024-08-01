1. Create a animation blueprint

![image](https://github.com/user-attachments/assets/6d2a2569-3f1c-4f54-9490-a657513a31e6)

2. Select a skeleton for the animation blueprint

![image](https://github.com/user-attachments/assets/a4849f89-049c-43bb-b1b6-8808472a0d99)

Open the animation blueprint, in the AnimGraph, add a state machine.

![image](https://github.com/user-attachments/assets/113f5e4f-f680-443a-a67f-92ad6e1c048c)

Connect the state machine to the results node of the output Animation

![image](https://github.com/user-attachments/assets/4e436936-2a33-460e-a065-0ca0b14b7a79)

Double Click open state machine

![image](https://github.com/user-attachments/assets/1b06a3f9-6c46-4099-9bcc-bfc353551fca)

Add state for each animation you want, I created 2, walkingState and idleState

![image](https://github.com/user-attachments/assets/79e05ab4-fc1f-4018-802d-73d3177ed088)

Double Click the state, drag in the animation to use for that state (Do this for all states)

![image](https://github.com/user-attachments/assets/c717cd90-f238-4bbc-97e9-ec60c4582c20)

Create the transitions between state

![image](https://github.com/user-attachments/assets/fc8601e6-5121-4d0d-95fd-c55ea46c3869)

Open Transition Graph

![image](https://github.com/user-attachments/assets/2352fa05-6442-4e70-8a9f-ce88ab541881)

Create Boolean Var for the state

![image](https://github.com/user-attachments/assets/d0467635-961e-423b-8e59-17eb33303953)

Set the logic to allow the transition (in this example when IsWalking == true)

![image](https://github.com/user-attachments/assets/378c3c6d-e625-402c-ba1f-ca6e3cbdba86)

Now we can add the animation blueprint to a actor blueprint and modify its state machine variables with key presses

Create an actor blueprint 

![image](https://github.com/user-attachments/assets/0cd7a6dc-6a84-43a3-aa18-7bc797d10686)

Add a Skeletal Mesh
 
![image](https://github.com/user-attachments/assets/8097c8e8-c37b-4af1-aec4-0ec59645e7e6)

Select the skeletal mesh and add the animation blueprint 

![image](https://github.com/user-attachments/assets/82a9d664-3d02-4c16-b9c5-02e10690c81a)

Select the skeletal mesh and add the Mesh

![image](https://github.com/user-attachments/assets/d094904e-cdba-4b0a-8a1d-4ab130be81f4)

Now if you place the actor into the scene, you should see the mesh and animation working properly.
To update the animation, add logic to the actors blueprint, reference the animation blueprint and update the variable that relates to that animation transition. (i.e. set isWalking = true)

![image](https://github.com/user-attachments/assets/ffd16ab7-d07f-4c57-bb53-dec9b94b8f89)



