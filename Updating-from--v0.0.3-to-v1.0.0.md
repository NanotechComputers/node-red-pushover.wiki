

Navigate to Manage Palette and click update to 1.0.0

![image](https://user-images.githubusercontent.com/3450180/185259165-f4e12291-686f-4fb7-8710-917219bba803.png)

View the log and make sure that the package has been updated successfully

![image](https://user-images.githubusercontent.com/3450180/185259383-2d7cdc76-84a2-43d8-9f6b-aca8850d0707.png)

Reboot the node-RED server (This needs to be done manually)

![image](https://user-images.githubusercontent.com/3450180/185259540-87603359-16c9-4c63-9be3-a099bcc79c6b.png)

If you have any existing nodes or credentials set up for pushover you will get the following errors

![image](https://user-images.githubusercontent.com/3450180/185259628-9b1a3a5c-a26c-482d-bd56-ed38e5853687.png)

![image](https://user-images.githubusercontent.com/3450180/185259712-a4172f0b-16da-4904-b5ed-9cfdf72ff97e.png)

You will need to remove these invalid nodes

Remove the invalid credentials by double clicking on the item

![image](https://user-images.githubusercontent.com/3450180/185259892-13105a2e-8a12-46cd-bce1-a2a27d95e081.png)

![image](https://user-images.githubusercontent.com/3450180/185259974-5fa5a9d8-05da-49d7-ba32-40a26b009bd3.png)

Click delete

Find the new nodes on the left under the Pushover category and add the required node to your project

![image](https://user-images.githubusercontent.com/3450180/185260097-1628c5e8-3b3e-4a33-9f8f-bd2b4da9f6ac.png)

![image](https://user-images.githubusercontent.com/3450180/185260172-7bd98e59-b2c4-4f3d-a085-5d6618eeeb97.png)

Add new Pushover Credentials

![image](https://user-images.githubusercontent.com/3450180/185260226-2cc4f545-27af-46f2-9281-0430455dcdcf.png)

![image](https://user-images.githubusercontent.com/3450180/185260280-0961b412-ea7d-406c-9439-264a3861f1b0.png)

You should now be able to publish your flow and everything should work as it did before



