# Robotic Arm Class/Arm.py
### This class is in revision 1

This python class allows you to use inverse kinematics and forward kinematics.

# Class Breakdown
[initialization](#initialization)

[angles](#angles)

[dh](#dh)

[inverseKinematics](#inversekinematics)

[forwardKinematics](#forwardkinematics)

[example](#example)

## initialization:

### Parameters

**lengths**: the length of each link in the form [offset, link1, link2, link3]

**units**: This is the multiplication factor to get your lengths into meters. If not given, defaults to meters.

## angles

### Parameters

None

### Returns

array of angles for each link in order [q1, q2, q3, q4]

## dh

### Parameters

**theta**: rotation around the z axis

**d**: translation in the z axis

**a**: translation in the x axis

**alpha**: rotation around the x axis

### Returns
            
Transformation matrix of how to achieve the desired translation and rotation 

### More Information

More information can be found [here](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters)

## inverseKinematics

### Perameters
            
***x, y, z***: position of the end effector in cartesian format 

**l1** (optional): length of the first joint. If this is not given, will use the lengths given at initialization. This will not override the lengths that were set at initialization.

**l2** (optional): length of the second joint. If this is not given, will use the lengths given at initialization. This will not override the lengths that were set at initialization.

### Returns

**q1**: angle that the first joint makes with the base

**q2**: angle that the second joint makes with the first
            
**q3**: angle that the third joint makes with the second

>>> return [q1,q2,q3]

## forwardKinematics
### Parameters

**q**: array of angles of each link in the format [q1,q2,q3,q4]
                
**lengths** (optional): the lengths of each link. If none are given then will use the lengths given at initialization.
                
### Returns

**x_joints**: all the x coordinates for the joints

**y_joints**: all the y coordinates for the joints

**z_joints**: all the z coordinates for the joints
                
    >>> return [x_joints, y_joints, z_joints]

## Example:
    arm = displayArm([0.2, 3, 2, 1.5],0.3048) # 0.3048 is the conversion from feet to meters
    q = arm.inverseKinematics(x_value, y_value, z_value)\n
    [x,y,z] = arm.forwardKinematics(q)
    import matplotlib.pyplot as plt
    from mpl_toolkits.mplot3d import Axes3D
    fig = plt.figure(1)
    ax = fig.add_subplot(111, projection='3d')
    ax.plot(x,y,z)
 
