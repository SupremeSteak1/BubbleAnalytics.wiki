# Technical Overview of all classes
Currently this information is only applicable to the dev branch, and was last revised on 11/13/2016. The information in here will likely be split up in a future revision to increase readability.

## main.py

The first part of this file contains uninteresting code, and the first bit of interest is between lines 26 and 31. Let's look at some of the code:
    
    window = GUI(root)
    window.addCheckbox("This is the 1st box",10,10,CHECKBOX_CHECKED,a)
    window.addCheckbox("This is the 2nd box",10,40,CHECKBOX_UNCHECKED,b)
    window.addCheckbox("This is the 3rd box",10,70,CHECKBOX_CHECKED,a)
    window.addCheckbox("This is the 4th box",10,100,CHECKBOX_UNCHECKED,b)
    window.addButton("Test button 1",10,130,BUTTON_DISABLED,c)
    
This code is an implementation of tkinter as a way to build a window from a decentralized point. The exact implementation of this will be discussed later, but for now take note of the way that it is used. First, an instance of it is made, and then elements are added using methods built into the GUI class. There is currently support for checkboxes and buttons, with more coming soon.

The next segment of code is used for loading information from images. This is where the most complicated code will be found when discussed further. It also contains one of the main features of the program. Note that the implementation of it is quite easy:

    
    imageLoader = ImgLoader()
    imageLoader.load("test3.png")
    imageLoader.save("save_file.dat")
    
The first line of code simply creates an instance of the object, the actual use of it is in the next two lines. There are two steps needed to successfully extract information from an image: the first is to load the image into the imageLoader, and the next is to save the extracted information to a file. This is accomplished by the remaining two lines and is fairly self explanatory. The file ending on the save function are obviously arbitrary, but a standard will likely be introduced later on.

The remaining section of code loads a file that was created using the process discussed previously and prepares it for use:

    file = open("save_file.dat")
    loader = FileLoader(file)
    loader.parse(VERBOSE_OFF)
    for question in loader.getSheetByID("00000000").getQuestions(VERBOSE_OFF):
        if int(question.getID()) == 2:
            print question.getAnswer()
    
The first two lines of code consist of opening an file and then using it to create an instance of the FileLoader class. The next line of code parses the file using the parse function which has an optional verbose mode. The constant is just a name for 0 or 1. Once the file has been parsed (opened) it can be used. The last three lines of code show an example use case of it where the answer to the question with ID 2 on sheet 0 is found and printed out.

This entire class will likely be deprecated later, but for now it functions as the hub for testing code.

## MainWindowManager.py

This class is the base of the entire GUI system. It contains many of the base setup for any and all smaller windows which will be used. It controls the screen where the user spends the most of his/her time and has many different features. Lets start with the __init__ method:

    Frame.__init__(self,parent,background="white")
    self.parent = parent
    self.initUI()

This code is (obviously) the first code run when the object is created, very near the start of the program. What it accomplishes is creating the tkinter Frame and calls the initUI method which we will look at next:

    self.parent.title("Main Menu")
    self.pack(fill=BOTH, expand=True)
    self.var = BooleanVar()

This code is where the majority of the GUI framework is initialized. It is here that the title is set, that we pack the frame, and that we initialize a boolean variable. The last section of note is the element adding section. We will look at a single instance of this framework as they are all very similar:

    R1 def addCheckbox(self,text,xc,yc,toggled,function):
    R2    cb = Checkbox(self,text,function)
    R3    if toggled:
    R4        cb.get().select()
    R5    cb.get().place(x=xc,y=yc)
    R6    return cb

All the adding methods take similar forms (most are nearly identical). The method name always takes the form of add[type]. This makes them easy to identify and use. They always accept an x and y coordinate along with various other options, most notably, text and function references. Within the method there is code which creates an instance of the respective GUI element. This is seen in line R2. In this checkbox example, there is an option to have it start selected. This is the job of the if statement on lines R3 and R4. Line R5 places the element onto the window at the given x,y coordinates. Lastly, the created object is returned for future reference and editing.

There exists a method for each different element that has been implemented so far. The code for each element will be covered later on this page.

## Other classes and files
More classes and files will be added in the future.