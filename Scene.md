Scenes are the main way to make a level or world. The scene system work by using the abstract class Scene and the SceneManager to switch scenes. In the Main.Java is the following line of code `SceneManager.SwitchLoadedScene(new MainScene());` This makes sure the MainScene is loaded first in the whole project.

# Creating a new Scene
To Create a new scene create a java script. In the script you add to the end of you class extends Scene Like this `public class MainScene extends Scene {}` This will give you an error if you just hover over it and pres implement methods. 

now the script will look like this:
```Java
package Scenes.TestScene;

import abstractions.Scene;

public class BlankScene extends Scene {
    @Override
    public void Update() {

    }

    @Override
    public void RenderScene() {

    }
}

```

## Switching Scene

If you want to use the script on startup then go to main.java and instead of MainScene put your scene in the following line of code `SceneManager.SwitchLoadedScene(new MainScene())`

![Screenshot from 2024-05-21 16-21-27](https://github.com/Devilskey/Simpel-Java-Game/assets/75372150/fd406105-f5e4-4ada-ad97-93198ed80f33)

# Adding tiles 

To add tiles into your scene we need to use the Tile object. 

# Loading a map from an Tiles

# Adding camera movement

