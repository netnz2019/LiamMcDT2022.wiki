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
  
## 02 - 08 August  
### Table Class  
Originally I planned on having several listframes next to each other to make a table, unfortunately, I have found that list frames cannot be packed using the 'grid()' function. To solve this, I have decided to use a 'for' loop. Firstly, the I use the 'len()' function to get the total amount of row and columns from the product list. **_Note: the image below uses a test list._** Then, I used two 'for' loops to make a Label widget for each item in the the list.  
![image](https://user-images.githubusercontent.com/107654582/190938352-415a3403-845c-47f0-982d-5e8b204e7338.png)  
  
### CSV Reader Bug  
When I imported the csv file I used for the product list, it imported a list of lists. As mentioned above, I used this to create a table of values. 
  
### Stakeholder Meeting  
