# Robotic Arm Class/Arm.py
### This class is in revision 1

This python class allows you to use inverse kinematics and forward kinematics.
***

Class Breakdown
* [initialization](#initialization)
* [angles](#angles)
* [angle_from_dot_product](#angle_from_dot_product)
* [dh](#dh)
* [project_along_vector](#project_along_vector)
* [IK](#IK)
* [FK](#FK)
* [example](#example)


## initialization:
***
### Parameters
* ***lengths*** : array_like
    * the length of each link in the form [offset, link1, link2, link3]
* ***units*** : scalar (optional)
    * conversion factor between whatever units the lengths are and meters. For example, if the lengths were given in feet then the conversion factor would be 0.3048
* ***q1*** : scalar (optional)
    * initial rotation of the base in radians
* ***q2*** : scalar (optional)
    * initial rotation of link 1 from the base in radians
* ***q3*** : scalar (optional)
    * initial rotation of link 2 from link 1 in radians
* ***q4*** : scalar (optional)
    * initial rotation of link 3 from link 2 in radians

## angles
***
### Parameters
* None

### Returns
* ***q1*** : scalar
    * angle of the base
* ***q2*** : scalar
    * angle that the first joint makes with the base
* ***q3*** : scalar
    * angle that the second joint makes with the first
* ***q4*** : scalar
    * angle that the third joint makes with the second

## angle_from_dot_product
***
### Parameters
* ***a,b*** : array_like
    * 1x3 arrays that you want to find the angle between
### Returns
* ***theta*** : scalar
    * the angle from the dot project of a and b
    
## dh
***
### Parameters
* ***theta*** : scalar
    * rotation around the z axis
* ***d*** : scalar
    * translation in the z axis
* ***a*** : scalar
    * translation in the x axis
* ***alpha*** : scalar
    * rotation around the x axis

### Returns
* out : array_like      
    * Tranformation maxtrix of how to acheive the desired translation and rotation. This array is 4x4.

### More Information
* More information can be found [here](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters)

## project_along_vector
***
Solve for the point px,py,pz that is on a vector with magnitude L away in the direction between point 2 and point 1, starting at point 1
### Parameters
* ***x1, y1, z1*** : scalars
  * point 1
* ***x2, y2, z2*** : scalars
  * point 2
* ***L*** : scalar
  * Magnitude of vector?

### Returns
* ***out*** : array_like
  * projected point on the vector

### More Information
* Information about what and where this information was pulled from can be found [here](https://math.oregonstate.edu/home/programs/undergrad/CalculusQuestStudyGuides/vcalc/dotprod/dotprod.html) and [here](https://en.wikipedia.org/wiki/Vector_projection)

## inverseKinematics
***
Preforms Inverse Kinematics on the arm using the known lengths and last positions. This uses the FABRIK method. See the more information section for information on the FABRIK method.
### Parameters
* ***x, y, z*** : scalars
  * desired location
* ***tol_limit*** : scalar (optional)
  * tolerance between the desired location and actual one after iteration
* ***max_iterations*** : scalar (optional)
  * maximum itterations that the function is allowed to run
### Returns
* ***q1*** : scalar
    * rotation of the base about the z axis
* ***q2*** : scalar
    * rotation of first link relative to the base
* ***q3*** : scalar
    * rotation of the second link relative to the first link
* ***q4*** : scalar
    * rotation of the third link relative to the second link
* ***x_joints*** : array_like
    * x points for all the joint locations
* ***y_joints*** : array_like
    * y points for all the joint locations
* ***z_joints*** : array_like
    * z points for all the joint locations
### More Information
* Overall algorithim: solve for unit vectors going backwards from the desired point to the original point of the joints, then forwards from the origin, see [youtube video](https://www.youtube.com/watch?v=UNoX65PRehA&t=817s)
        

## forwardKinematics
***
Preforms forward kinematics. This uses known angles to compute the resulting end effector location. 
If this is called with no parameters then the stored values for q1-q4 and l1-l4 are used.
### Parameters
* ***q1*** : scalar (optional)
    * angle of the base
* ***q2*** : scalar (optional)
    * angle that the first joint makes with the base
* ***q3*** : scalar (optional)
    * angle that the second joint makes with the first
* ***q4*** : scalar (optional)
    * angle that the third joint makes with the second
* ***l1*** : scalar (optional)
    * offset joint of the first link
* ***l2*** : scalar (optional)
    * length of the first link
* ***l3*** : scalar (optional)
    * length of the second link
* ***l4*** : scalar (optional)
    * length of the third link
### Returns
* ***x_joints*** : array_like
    * x points for all the joint locations
* ***y_joints*** : array_like
    * y points for all the joint locations
* ***z_joints*** : array_like
    * z points for all the joint locations

### More Information
* More information on forward kinematics can be found [here]( https://en.wikipedia.org/wiki/Forward_kinematics)

## Example
```
  # animated example of how the arm moving around
    arm = displayArm([0.001,3,2,1.5],
                     units=0.3048,
                     q1=45.0/360*2*np.pi,
                     q2=60.0/360*2*np.pi,
                     q3=-30.0/360*2*np.pi,
                     q4=-30.0/360*2*np.pi)
                     
    import matplotlib.pyplot as plt
    from mpl_toolkits.mplot3d import axes3d
    import matplotlib.animation as animation
    
    fig = plt.figure("Arm Demo")
    ax = fig.add_subplot(111, projection='3d')
    
    ax.set_xlabel('x')
    ax.set_ylabel('y')
    ax.set_zlabel('z')
    
    plt.show()
    
    # Time matrix for example helix path
    N_cycles=3
    T=1.0
    
    dt=T/100.0
    Nt=int(round(N_cycles*T/dt))
    t = np.array(range(0,(Nt-1),1))*dt
    
    x=1.7*np.cos(2*np.pi*t+np.pi/8)
    y=1.7*np.sin(2*np.pi*t+np.pi/8)
    z=1.05-.5*t
    
    def animate(n):
        # find angles for x, y, and z
        [q1,q2,q3,q4,x_joints,y_joints,z_joints] = arm.IK(x[n],y[n],z[n])
        
        # clear and plot the data
        ax.clear()
        plt.hold(True)
        ax.plot3D(x_joints,y_joints,z_joints            ,color='b',label='links')
        ax.plot3D(x,y,z                                 ,color='y',label='path')
        ax.scatter3D(x_joints[0],y_joints[0],z_joints[0],color='g',label='p1')
        ax.scatter3D(x_joints[1],y_joints[1],z_joints[1],color='r',label='p2')
        ax.scatter3D(x_joints[2],y_joints[2],z_joints[2],color='m',label='p3')
        ax.scatter3D(x_joints[3],y_joints[3],z_joints[3],color='k',label='p4')
        #ax.scatter3D(0,0,0                              ,color='k')
        ax.legend()
        ax.plot3D([-.5,.5],[ 0,0],[0,0],color='k')
        ax.plot3D([0,0],[ -.5,.5],[0,0],color='k')
        
        ax.set_xlabel('x')
        ax.set_ylabel('y')
        ax.set_zlabel('z')

        ax.grid(True)
        plt.hold(False)
        plt.show()
        
    ani = animation.FuncAnimation(fig,animate, range(1,Nt-1),interval=100)
```