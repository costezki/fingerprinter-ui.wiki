# Report on the version (0.4)

### Introduction:
The project was significantly reconstructed. Outwardly, it remained the same, except for corrected
shortcomings in the display of content. Unlike the previous version, the structure of the code was changed,
the folder **"views"** was added where **"Diff"** and **"Stats"** are now stored, which allowed the project to be split into
several parts, which improves the readability and logic of the project structure. The **"autoform"** system was
added, using **"SimpleSchema"**, this move gave the elegance code and easy access to the validation of the
transferred variables.

### The disadvantages of this change compared to the previous version of the project:
1. The ability to download a file when submitting a form has been removed. It was replaced with the fact
that when adding a file to `input[type="file"]`, it was immediately loaded onto the server.
2. If the client in the form chooses the wrong file that he wanted, then this file will be uploaded to the
server and will occupy extra space, it will be useless for calling **"Phyton"** script.
3. In the process of creating a **"PDF"** file, a duplicate is created, the first file is created when a Python script
is generated, and the 2nd file is created when added to the **"Collection"** to obtain a link to download the
file.
4. The file in the **"mdg"** folder, which is called **"validateMehtods.js"**, has **"mdg"** methods and methods for **utils**.
5. The **"/ uploads"** folder should be created in the root directory. The created folder should be given the
rights to write and read. This worsens security.
6. In setting templates **"Diff"** and **"Stats"**, **"ReactiveVar"** was named **"currentUpload"**, which always returns
false and is not used anywhere.

### Advantages of this change in comparison with the previous version of the project:
1. The **"views"** folder was created where **"Diff"** and **"Stats"** were moved. Now it became clear that the
**"layouts"** folder refers to the whole page loaded in the browser and shown to the client, and **"views"** are
parts of the **"layouts"** that are combined into a whole page.
2. Functions in the file **"validateMehtods.js"** were divided into smaller parts, each function is only one
process of executing the program.
3. Forms in **"Diff"** and **"Stats"** pages created using the package **"autoform"** and **"SimpleSchema"**, it allowed to create beautiful forms and also better to control the entered data by the user using the capabilities
of **"SimpleSchema"**.
4. The method that uploaded the file to the **"Csv"** Collection was moved to the **"utils.js"** file and named
**"uploadFile"**, this improved the readability and logic of the code.

### Proposals for improving the front-end part of the project:
1. Change the color gamut of pages, make more colorful.
2. Make mobile version of the application.
3. When you click on buttons that have any actions, notify the user about the status of the function of
this button.
4. When you click on the **"PDF"** file generation button, display a popup that shows the status of all **"Phyton"** script actions, as well as the progress time indicator, and when finished, print the text with the button
for downloading the file.

### Proposals for improving the back-end part of the project:
1. Combine **"Diff"** and **"Stats"** in **"SimpleSchema"**, creating one form and one template, thereby reducing the
amount of code and not losing readability and logic.
2. Display information about the **"Python"** script process to the client.
3. Instead of writing a file to the **"Csv"** **"Collection"** and creating a duplicate, you need to use the mdg
callback return value to get the download link.
4. Attempt to introduce in the **"SimpleSchema"** **"FileCollection"**, to download a file from the form.
5. From the file **"validationMethods.js"** move functions not pre-designated for export to another file, like
**«utils.js»**. Where it will be understood that they are as an addition to **"mdg"** methods.
6. In the client part of the project, write comments to the functions or declared **"ReactiveVar"** and
**"Session"** variables.
7. Do not use **"Session"** variables, if possible, and if not, after the **"PDF"** file was created, delete these **"Session"** variables.
8. Upload files from the form only when the submit form was generated, to avoid unnecessary
downloads of files.
9. After downloading the finished **"PDF"**, clear the folder it's unnecessary files.
10. Stylize the button for uploading files.
11. Create a folder with a unique name, where the files of the current **"PDF"** generation session will be
stored, for easy cleaning after the process.
12. After generating the **"PDF"** and downloading it, let the client immediately re-start using the form again,
without updating the page.

### Remarks:
1. Session variables are not deleted after the process of generating a **"PDF"** file has been completed.

## Conclusion:
The new version of the project is an improved version of previous versions. The code for understanding and
improving the logic of the project was structured. Added popular packages for automatic creation of forms
and their validation (**"autoform"**, **"SimpleSchema"**). This report shows the pros and cons of the current version
of the project and about previous versions. The report was built on a thorough analysis, which also includes
testing and viewing the entire code of the current version of the project. In proposals for project
improvements, there are aspects that require special attention, to improve this project and the subsequent
ones being created.