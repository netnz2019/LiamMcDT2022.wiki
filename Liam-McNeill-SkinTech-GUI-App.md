## 05 - 11 August  
### Stakeholder Meeting  
I began the week with a stakeholder meeting reviewing my plans for the order list UI. My Stakeholder mentioned they would like a few extra details with each order such as Invoice number + order number, Status (paid/unpaid), etc. They also mentioned that they would like me to add a login page which I had actually forgotten about. I will start researching how to use canvas in python to do this. They have also asked that I colour code my UI and I change orders from having a dropdown box to opening a new tab.  
**_ADD IMAGE HERE_**  
  
### Save/Open File System  
Last week I added a save file system but it had a bug where you could save the file but it wouldn't show in the files folder. I added a bit of extra code to the bottom of the function that solved the problem. I also added a open file option as, in my last stakeholder meeting, my stakeholder mentioned how they keep different lists for different months.  
**_ADD IMAGE HERE_**  
  
### Order List Bug  
I've also found a bug with the order list. When an order is selected and then deleted, the lower orders will move up. and no order in the list will be selected/highlighted. If you then keep pressing the delete button, the order that is now in the place of the old order will be deleted which can then repeat. I am first going to make a proper table of a order list before fixing this bug as it might be fixed whilst finishing the order list.  
**_ADD IMAGE HERE_**  
  
## 02 - 08 September  
### Table Class  
Originally I planned on having several listframes next to each other to make a table, unfortunately, I have found that list frames cannot be packed using the 'grid()' function. To solve this, I have decided to use a 'for' loop. Firstly, the I use the 'len()' function to get the total amount of row and columns from the product list. **_Note: the image below uses a test list._** Then, I used two 'for' loops to make a Label widget for each item in the the list.  
![image](https://user-images.githubusercontent.com/107654582/190938352-415a3403-845c-47f0-982d-5e8b204e7338.png)  
  
### CSV Reader Bug  
When testing the code above, everything went fine, but when using my data I imported from a csv file, the program wouldn't run. To solve this problem, I switched back to the test list, and printed out the data from the csv file.   
![image](https://user-images.githubusercontent.com/107654582/191636993-f9f42442-78da-4668-914f-504726ea6452.png)  
There were three main problems with the code.
1. When I imported the csv file, it imported a list of lists. This was bad as the code was written in a way that only worked with a list of tuples. This was solved pretty easily by just editing the 'Data' variable to convert each list inside the main list into tuples.  
2. The first value of the first tuple had a weird symbol in front of it 'ï»¿'. This didn't break the code in any way, just didn't look nice. This happened due to the way I downloaded the csv file. This was pretty easy to solve as I just redownloaded the csv file but without BOM at the end of the file.
3. The last thing to do was to delete the last column in the csv file. The product list file I was given by my stakeholder had a quantity column that was left empty. This just meant there was an empty column at the end of each row. To fix this I just went into the csv file and deleted the column.
  
### Stakeholder Meeting  
In this weeks stakeholder meeting,  
  
## 23 - 29 September  
### Improvements on Table  
  
### Bug Fix  
  
## 14 - 20 October  
### Add order function  
This week I added an 'add' function that will add orders to the order list. The use of this function is quite simple, it simply there so that the user can add orders to a list of orders. The way this works is by adding a bunch of widgets down at the bottom of the screen for each individual piece of information required that is then stored in its own variable. Each variable is then added to a tuple which is then added to the list of tuples the 'table()' function reads from. To update the table, the 'table()' function is recalled at the end of the 'add()' function.  
**_ADD IMAGE HERE_**  
  
### Order List Bug Fix  
When trying to add the tuple to the list of tuples the 'table()' function reads from, there was a bug where the tuple was actually a list. The way I had it working was that initially I'd create a list called 'order' that values would then be entered into using '.append()' then, the list would be converted into a tuple from there. The reason I started off with a list instead of a tuple was that '.append()' didn't work with tuples, so I though I could try get around it by doing this. Initially I thought I'd use the same conversion technique I used for the csv file but I found out it didn't and instead made it so the program couldn't read it at all. After a bit of research I tried a few different techniques all leading me back to first square where the order would be a list instead of a tuple. 