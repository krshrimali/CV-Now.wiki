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