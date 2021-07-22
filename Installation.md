# Installation guide

This project has not been tested on a macOS platform. If you find a compatibility or installation problem, please create a pull request to resolve it, or create an issue. 

## Prerequisites
Be sure to have Git Bash installed and have it enabled in your IDE or text editor environment. 

## Step 1
Clone the FoundationCLI project folder (unzipped) in your user directory. On Windows, this is your `C:\Users\UserName` drive by default. macOS users can use their respective user directory.

Clone this repository through Git Bash, Github Desktop, or download it as a ZIP. 

![Imgur Image](https://imgur.com/ml8G0mt.jpg)


## Step 2
Create a file named `.bashcr` in your user directory. This creates the file where we map our command alias to the JAR file. For Windows users, this file should also be in your `C:\Users\User`directory.

## Step 3:
Create an alias of your choice in the `.bashcr` file. Personally, I chose `fo`, short for 'foundation'. Map this to the location of your JAR file.

### Format
`alias <alias-label> 'java -jar <path-to-jar>'`

### Example
`alias fo 'java -jar C:\\Users\\JohnDoe\\FoundationCLI\\FoundationCLI-1.0.jar'`

### Warning
The examples in this Wiki all assume the alias is `fo`. If you set a different alias, you obviously can't use `fo`, so remember to change that to your respective alias.




