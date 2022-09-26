To support live changes to the UI when the database is updated by another source, a subprocess is opened running a Firebase stream created with the pyrebase library to listen to changes to the users database branch. The streams are contained in a class located in the [DB_Functions](https://github.com/gsm999/TeamBlue_Porcupass/blob/main/src/DB_Functions.py) file:

***

```
class startStream():
    def __init__(self, accmethod, settmethod, username):
        self.accstream = UserInfo.child("users").child(username).child("Accounts").stream(accmethod)
        self.settstream = UserInfo.child("users").child(username).child("PasswordSettings").stream(settmethod)
    def close_streams(self):
        self.accstream.close()
        self.settstream.close()
``` 

***

The class is initiated by the main window and changes from the thread are passed to the HomeScreen object through a PyQt5 signal to ensure proper thread ownership of the generated UI objects:

***

```
class Comm(QObject):
    accsignal = pyqtSignal()
    settsignal = pyqtSignal()
```

***

```
def accstream_handler(self, message):
         self.guiupdate.accsignal.emit()
```

***


The accounts display is then rebuilt using the method passed to the startStream class by the HomeScreen