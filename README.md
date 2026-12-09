# Predicting Authorship
AI/ML Final Project

Files:
Kfold_decision_tree.ipynb
  Jupiter Notebook analysing the given CSV file.
Poe_NotPoe_40words.csv
  Word frequency data for several texts by author.

This notebook uses a K-fold decision tree to predict whether or not Edgar Allen Poe wrote a certain text
based on the frequency of 40 selected words. 

## Setup

Install [Pixi](https://pixi.sh/) if it is not already available, then set up
the project environment from the repository root:

```sh
pixi install
```

### Set Pixi as the VS Code workspace environment

1. Install the [Pixi Code VS Code extension](https://marketplace.visualstudio.com/items?itemName=renan-r-santos.pixi-code).
2. Open the Command Palette with `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS).
3. Run **Python: Select Interpreter**.
4. Select the interpreter from this workspace's Pixi environment, typically
   `.pixi/envs/default/bin/python` on Linux or macOS. VS Code may display it
   by the workspace name.

You can also open a notebook and use **Select Kernel** in the notebook toolbar,
then choose the `.pixi/envs/default` Python kernel.

### VS Code terminal tasks

The workspace's [`.vscode/tasks.json`](.vscode/tasks.json) provides two
terminal tasks:

- **Open Pixi Shell** opens a Bash terminal from the project directory.
- **Activate Pixi Environment** runs `pixi shell` in the project directory.

Run either task with **Terminal > Run Task** or open the Command Palette and
choose **Tasks: Run Task**.

