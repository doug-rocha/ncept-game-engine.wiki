**First step:** create a project\
**Second step:** add the library to your classpath\
**Third step:** extends your class with GameManager\
**Fourth step:** instantiate a Window in your Constructor and show it\
**Fifth step:** Enter a GameLevel

### Example code
```
import com.ncept.engine.renderEngine.core.GameManager;
import com.ncept.engine.renderEngine.core.Window;

public class StarsGame extends GameManager {

    public StarsGame() {
        Window win = createWindow("Example", 1280, 720, 2); //title, width, height, buffers
        win.show();
    }

    public static void main(String[] args) {
        StarsGame sg = new StarsGame();
        sg.enterLevel(new YourGameLevel(0), true); //GameLevel, do_init
    }

}
```