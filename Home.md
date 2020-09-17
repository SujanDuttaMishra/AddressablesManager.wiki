
Install unity Addressable and Set up 

Copy Provided settings inside (package manager /addressable manager /settings) for [remote,default and local ]settings to addressableassetdata / asset group template. (if you know what they do and how to create them you can use your own). alternatively you can enter new settings on given field and create new settings.
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/copy_settings.png)

right click in any folder in your project 
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/SetFromFolder.png)

This will Create a scriptable object inside the folder , select it and check inspector!
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/create.png)


In inspector Set up folder settings
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/settings.png)

Now Your Scriptable object can be used in Manager To Auto load Manage for both on start / on Awake , Asset set as not auto load cab be loaded on demand by referencing to folder scrriptable found in every folder that became addressable.

follow addressable manager page wiki section for Further how ?




In Label settings ,add on start /onawake / none to do initial Set up , add remove extra labels as need and add FolderLabel 
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/label_settings.png)

Before Add 

***

![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/before_add.png)
after that click Add button
After Add (depending on label setting this may vary)

***

![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/after_add.png)

 Reassign values ( per object in folder you can set values )

***

![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/reassign_values.png)

After Values Reassigned
![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/afterreassign.png)

Check out Two Additional Scriptable object under Asset Data 

***

![](https://raw.githubusercontent.com/SujanDuttaMishra/com.addressablesmanager.core/master/Documentation~/globalonstartawake.png)
