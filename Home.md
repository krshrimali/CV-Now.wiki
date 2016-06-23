Welcome to wiki page of our project **CV-Now**. 

This project is based on Java Command Line, and the application allows you to create your resume in PDF Format. The format is simple and professional. 

***
Jump to: [Running the Application](#Running the Application) - [Building the App] (#Building the App) - [Using] (#Using) - [Modifying] (#Modifying) 

## Running the Project

CV-Now is very easy to use. Download the repository from GitHub. Import it to any of the IDEs available (Eclipse/Netbeans preferably). Once done, download the following libraries from the sources available on internet: 

1. [iText PDF-5.5.9](https://sourceforge.net/projects/itext/files/latest/download?source=files) : Make sure to import library of iText PDF from the .zip file downloaded from the given link.

2. [jTattoo-1.6.11](http://www.jtattoo.net/downloads/JTattoo-1.6.11.jar) : Import the jTattoo library for better appearance of the application. In your source code, replace the code of: `public static void main(String[] args)` at the bottom of your code with: 

```
public static void main(String[] args) {
        try {
            
            // setTheme(String themeName, String licenseKey, String logoString)
            com.jtattoo.plaf.acryl.AcrylLookAndFeel.setTheme("Green", "INSERT YOUR LICENSE KEY HERE", "my company");
            
            // select the Look and Feel
            UIManager.setLookAndFeel("com.jtattoo.plaf.acryl.AcrylLookAndFeel");
            
            // start the demo application
            new SimpleThemesDemo();
            
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    } 
    
} // end class SimpleThemesDemo
```
For more information, refer: [jTattoo How-To](jtattoo.net/HowTo.html)

Once done with this, now run your program using the IDE. It should work comfortably, if there are any errors, shoot a mail at: cvnow001@gmail.com

## Building the Project

To build the project into a .jar file, choose the option _Clean and Build_ if you're using Netbeans. For Eclipse, there should be an option to Export the project into a .jar file. For more information, refer:

[Creating .jar file of the Project on Netbeans](http://stackoverflow.com/questions/9681876/how-to-create-a-jar-file-in-netbeans)

[Creating .jar file of the project on Eclipse](http://stackoverflow.com/questions/9323288/how-do-i-build-a-java-project-in-eclipse-to-create-an-external-jar)

Once done, you'll find the .jar file created in your _dist_ folder of project directory.

## Using the App 

To use the App, refer to README.md file. I've extracted the information from there to assist the users.

### How-To Instructions 
1. Filling the information:
   * Make sure to take care of spaces and indentation. 
   * We recommend you filling all the information that has been asked. 
2. Generating the PDF
   * Move step by step, fill in the required information and make sure to not leave any field empty.
   * The PDF generated will be saved in the project's directory. 

## Modifying the Project

To modify this project, click the _Fork_ button in the top-right corner of this page, and then clone your fork from the command line by replacing _username_ with your GitHub username:

```
git clone git://github.com/username/CV-Now-
```

**Note** : Make sure to read the License (LICENSE.MD) as well.