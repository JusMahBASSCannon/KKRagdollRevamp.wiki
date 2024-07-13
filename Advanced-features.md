Here are features that could be useful to developers or power users.

## Toggle Ragdolls From Other Plugins
Inside of each char_### GameObject, the KKRagdollPlugin component attaches itself. From here, there is a publicly avaliable variable called `fireRagdoll`. Other plugin developers can set this variable to `true` on a character to automatically start ragdoll sim and vice versa.

## Save Ragdoll Pose
1. Toggle the ragdoll on and move it to the desired position.
2. Go to Kinematics -> IK or FK -> Refer to Animation
3. Toggle the ragdoll off
4. Enable IK or FK

## Animations
Ragdolls work with items in the "Animations" tab. Just press the ragdoll toggle button at anytime during the animation.
