Welcome to the Strangeman.SceneHelper wiki!

This wiki is still in development.

If you are looking for help in implementing this solution, first I recommend checking out the example folder for TimedSceneTransition and LogoLoading.

To implement this solution: 
1. Create a class, inherit from LoadingGraphicController
2. Implement your loading progress logic (adjust graphics, etc.) by overriding LoadingProgress(float)
3. Implement your own allow load completion logic if desired (in the example we wait for a key press)
4. Create a prefab of the class on a gameobject
5. Create a class, inherit from SceneTransition
6. Implement your transition timing logic (time, graphic condition i.e. fade, etc.)
7. Create a prefab of the class on a gameobject
8. Create a Scene Configuration ScriptableObject
9. Assign the scene you are creating transitions / loading graphics for & the prefabs you just created
10. Call StartLoad() on the config object.