# User Interface

The first thing you will see within a game is the User Interface (UI). So we made a functional UI that works and looks appealing for the player. The UI consists of multiple elements, but mostly out of buttons and sliders. We will be handling every panel and important element on this wiki page.

The `Main Menu` currently consists out of 3 different buttons:
* Game modes
* Options
* Exit <br/>

## MenuManager

All 3 buttons have functions that either lead to another panel/menu, or will have another function like quitting the game. All these functions are handled in one single script called `MenuManager`.<br/>
The first function called `HandlePanels` manages the panels. This script can only access the panels that are added to the `nextpanel[]` list in the editor.
```cs
    [SerializeField] private GameObject[] nextPanel;
    [SerializeField] private GameObject currentPanel;

    public void HandlePanels(int i)
    {
        nextPanel[i].SetActive(true);
        currentPanel.SetActive(false);
        if (currentPanel == null) return;
            currentPanel = nextPanel[i];
    }
``` 
<br/>

The second function, `LoadScene`, has one simple function which is to load the desired Scene/Level for the players. This function makes use of the `SceneManagement` class which gives a developer the ability access Unity scenes through code.
```cs
    public void LoadScene(string loadNextScene)
    {
        SceneManager.LoadScene(loadNextScene);
    }
```
<br/>

The third and last function is also a simple function called `QuitGame`. This function can be added to a button in order to give the player the option to quit the game entirely.
```cs
    public void QuitGame()
    {
        Application.Quit();
    }
```
<br/>

## Resolution Controller

## Screen Size Controller

## Audio 