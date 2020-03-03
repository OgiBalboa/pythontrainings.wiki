Firebase is a online console which you can connect your app on it and track your apps statistics and have many features like this. So in this article we re going to learn how to connect our script to the storage where we created on firebase cloud. Thanks to Google for this app by the way.
First, we import firebase via pip.
* `sudo pip install pyrebase`
Then we need to create a profile on Firebase web server for our app. Do the following commands on firebase
1. Go to [Firebase web page](https://firebase.google.com/?gclid=CjwKCAiA-vLyBRBWEiwAzOkGVLKZ5Ddc6cpYTdwR5CQNoXhDHn_hjh4_Y6tJnNyMWhV1hcTFjJ9OIhoCjDcQAvD_BwE) and click on "Get Started" ( Warning!You have to connect your google account to start)
2. Then click "Add Project" and enter a name then click continue.
3. If you want your app to tracked by Google you can enable Google Analytics. 
4. After several secs your project will be read and Firebase console will open:
![](https://github.com/OgiBalboa/pythontrainings/blob/master/pictures/Screenshot%20from%202020-03-03%2009-47-44.png)
5. Click on highlighted button ( web) and pick a name again for app. Do not enable Firebox Host for now you can activate it later. Then a page with codes show up and you have to copy config variable and paste to any txt file we will use it later. 
![](https://github.com/OgiBalboa/pythontrainings/blob/master/pictures/configcopy.png)
6. Now go to main page again then click to Storage button on the bottom of Develop section left of the screen.Press "Get Started" Button and click next, you can change server region. After you click done your storage will be ready !
7. [IMPORTANT !] Go to your storage and click on "Rules" tab and remove following codes to allow to read and write.
![](https://github.com/OgiBalboa/pythontrainings/blob/master/pictures/rules.png)
* Now you have a storage where you can keep your datas online. First thing to do is creating folders on firebase storage for your needs. My suggestion is create update folder and info folder. Put your version infos on info folder and upload your files to update folder. Then your script will get infos from info folder than download the update. So lets start with writing or firebase script !
```python
import pyrebase # firebase module named pyrebase !
class firebase:
    def __init__(self):
        self.status = "loading" # this is an optional variable to give an output info to your main script.Dont use it if you just learning the basics firebase.
        self.admin_info = "" # this is optional too ! If you want to send a message to users of this script you should have this kind a variable 

        self.config = {
                      """ PASTE THE COPPIED CONFIG VARIABLE INDEX TO THIS AREA """
                    }
        self.firebase = pyrebase.initialize_app(self.config) #Initiate firebase by this code
        self.storage = self.firebase.storage() # And create a storage 
```
This is our __init__ function for firebase class. We have to load our firebase project and storage on python script. You might need self.status and self.admin_info variables when you will place this class in your main app. Now lets write download-upload functions to take a test drive for our script.
```python
    def upload(self,file_path,receiver):
        self.storage.child(file_path).put(receiver)
    def download(self,file_path,download_path):
        self.storage.child(file_path).download(download_path)
```
Theese are upload and download codes. You dont need to make a function for them cuz they re only 1 line, but i want it to be more clear, you will use firebase.upload( file_path-on your local system- , receiver-firebase storage-) 
For example if you want to upload a txt file named "training.txt" on the same path of our script. You can use os.getcwd() to make your script gets current file path than add "/trining.txt" to end of the path. And receiver variable is where you will put this file on your firebase storage. If you created Upload directory on your storage you can write your codes below : 
```python
import os
import time
class firebase:
   #......
firebase = firebase()
path = os.getcwd() + "/training.txt"
receiver = "/Uploads/trainings.txt" # here is a trick. You can change trainings.txt with another name but you should use same extension (.txt).
firebase.upload(path,receiver)
#now you can re-download it but you may need to give some time for this process
time.sleep(1)
download_path = #another path you want but remember to put training.txt on end.
firebase.download(receiver, download_path)
```
Now if you dont have any issues until this phase i can introduce you version control system !
You need to create a version.txt file to get your module infos from.
version file index must be like this to use my script. You can change the format later
```
version=1
date=01.03.2020
update
update-files
This is an update
-end-
```
first line will give us version number. I use int numbers. second will be date which i dont use it on script it is just here to see version date. 3rd line tells what will be happen with new version. It includes a keyword on it.on 4th line you have to place your update files path. This must be the path after your main app's path.For example if your main app's directory named training: /path/to/training/***** . The areas with * sign will be written on 4th line of version.txt . If you update your main.py on main directory and a script called train.py on the bin directory you should configure txt like this : 
```
version=2
date=01.03.2020
update
main.py,bin/train.py
Main and train modules updated.
-end-
```
Yes ! You split file names with "," character. 5th line will be our admin info .
```python
    def version_control(self):
        try:
            with open(version.txt,"r") as old_vers: #open current version.txt file
                old_vers = int(old_vers.readlines()[0].split("=")[-1]) # get version no from first line as integer
        except Exception as e:
            print(e)
        self.download("Info/version.txt").download(version.txt) #you can rewrite the path names for your own

        with open(version.txt, "r") as vers:  # now open new file
            version = int(vers.readlines()[0].split("=")[-1]) #get new version no
            vers.seek(0) # You have to use this to avoid errors that readlines function gives.(idk why :D )
            recipe = vers.readlines()[3].split(",") #this is our recipe for update files.
            vers.seek(0)
            self.admin_info = str(vers.readlines()[4]) # get admin_info
            vers.seek(0)
            if str(vers.readlines()[2]) == "terminate\n" or "terminate": # If you dont want users to reach your main app you can put a keyword like this to version file and use it on your main script.
                self.status = "terminate"
        if version - old_vers >= 1: # This section is up to you. Compare version numbers and do whether you want. But the we will use update function to download our new files.
            print("Auto update activated !")
            self.update(recipe)
            print("update completed.")
            self.status = "update"
        else :
            self.status = "okay"

    def update (self,recipe):
        for elm in recipe:
            if elm[-1] == "\n" : elm = elm[:-1] #Our output from readlines() function -file names- has \n on the end and we need to remove it.
            fname = elm.split("/")[-1] # split with "/" char and get last item that contains filename.
            print(elm)
            self.download("Update" + "/" + fname,pf.main+"/"+elm) #We need to create folder named "Update" on firebase storage and upload our new version file to this folder. and dont forget to upload version.txt to Info folder on storage.
        return "Completed"
```
* Here is the [full code](https://github.com/OgiBalboa/pythontrainings/blob/master/Firebase/firebase.py)
* __Credits__
* Special thanks to Eric for his [tutorial video](https://www.youtube.com/watch?v=I1eskLk0exg) about Firebase