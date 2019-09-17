1.Read the original documentation https://github.com/noHero123/silverfish/blob/master/README.md  
2.Clone this [repository](https://github.com/ChuckHearthstone/SilverFish) or download the zip file of source code    
3.Open solution with visual studio  
4.Replace the [repository folder](https://github.com/ChuckHearthstone/SilverFish/blob/master/Chuck.SilverFish.Test/TestBase.cs#L16) with your local repository  
5.Find the desired turn game board state from combat log file(The format is shown in step1), and **replace the file content in [test.txt](https://github.com/ChuckHearthstone/SilverFish/blob/master/Chuck.SilverFish.Test/Data/test.txt)**.  
   You can search the keyword like `mana 6/6` to quickly find the turn you want.  
6.Build the solution, visual studio will download log4net automatically and create a new folder named as **packages**  
7.https://github.com/ChuckHearthstone/SilverFish#for-developer  
8.Rebuild the solution  
9.Select menu Test-->Windows-->Test Explorer  
10.Debug the test method or run the test directly
![image](https://user-images.githubusercontent.com/3004057/64468632-a5795e80-d159-11e9-9f90-394e78e93a08.png)
11.You can also analyze the play field detail with actions in log file under your local repository subfolder Logs\ChuckSilverFishAi\CombatLogs