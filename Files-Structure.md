## Structure

This project doesn't have a very complex structure.

router.php(It's the router file, it has a own router structure, to create friendly urls)

/Config/*(There are the setting files, for example the file that calls the DB)

index.php(Load the Application and create an autoload for classes) <br>
|->Application.php(Get the url and call the respectives Controllers)  <br>
  |->Controllers/*.php(They are the control of the application, they call the Models and Views)  <br>