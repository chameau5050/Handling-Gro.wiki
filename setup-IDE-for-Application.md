# setup IDE for Application

***

## installing IDE : 

the IDE use the developpe the projet is pycharm, you can download pycharm at : https://www.jetbrains.com/pycharm/

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Finsmac.org%2Fuploads%2Fposts%2F2017-08%2F1503175868_pycharm.png&f=1&nofb=1)


## Set up Projet virtual Environement : 

1. Open pycharm 
2. Select file->open

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/OpenProject.png)

3. Select <PATH_TO_YOUR_REPO_FOLDER>\Handling-Gro\Application

4. Clic Ctrl+Alt+S to open the Python Interpreter menu

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/OpenInterpreterMenu.png)

5. Create a new virtual environment by on setting add

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/AddInterpreter.png)

6. Select virtualenv Environement of python 3.9 

7. afther creating a new virtualenv Environement you shoud see a yellow baner showing all the requirement in the projet

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/requerementBaner.png)

8. Click on install requirements

9. wait until all requirements are installed 


## Run Project

1. Click on Run->Edit Configuration

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/EditConfiguration.png)


2. Click on the + icon 

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/addExecutionConfig.png)

3. Select Python

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/selectPythonConfig.png)


4. Select Script path  <PATH_TO_YOUR_REPO_FOLDER>\Handling-Gro\Application\main.py

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/selectMain.png)

5. Repeat step 1-2

6. Select Python test->pytest

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/SelectPytest.png)

7. Select Script path <PATH_TO_YOUR_REPO_FOLDER>\Handling-Gro\Application\test\test_main.py

![](https://github.com/chameau5050/Handling-Gro/blob/main/Docs/Doc_picture_Application/selectTestMain.png)

8. run test_main, if all test pass you are ready to start coding
