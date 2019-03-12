### This page is from https://enginius.tistory.com/734

### 111-dim observation space
z (height) of the Torso -> 1

orientation (quarternion x,y,z,w) of the Torso -> 4

8 Joiint angles -> 8

3-dim directional velocity and 3-dim angular velocity -> 3+3=6

8 Joint velocity -> 8

External forces (force x,y,z + torque x,y,z) applied to the CoM of each link (Ant has 14 links: ground+torso+12(3links for 4legs) for legs -> (3+3)*(14)=84

=> 1+4+8+6+8+84 = 111


### 8-dim action space
Torque (value for -1 to +1) of each joint 

### Reward structure
Make a four-legged creature walk forward as fast as possible. 
Ant-v1 defines "solving" as getting an average reward of 6000.0 over 100 consecutive trials. 
```python
xposbefore = self.get_body_com("torso")[0]
        self.do_simulation(a, self.frame_skip)
xposafter = self.get_body_com("torso")[0]
forward_reward = (xposafter - xposbefore)/self.dt
ctrl_cost = .5 * np.square(a).sum()
contact_cost = 0.5 * 1e-3 * np.sum(
np.square(np.clip(self.sim.data.cfrc_ext, -1, 1)))
survive_reward = 1.0
 reward = forward_reward - ctrl_cost - contact_cost + survive_reward
```
: x-directional displacement - sum of squred torques - contact penalty + ..constant? 