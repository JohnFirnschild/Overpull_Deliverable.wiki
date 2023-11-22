Google and other Dark Fiber customers require spatial data as part of Lumen's Dark Fiber package.  
We are tasked with providing this data within Lumen's security policy and maintaining best practices.  

This is an outline of how the flujo de trabajo go

# What does this process achieve?  

Based on the requested info, spatial data is created and exported to a project specific filegeodatabase.  

# What are the expected outputs?  

The expected outputs include a Windows Directory, file geodatabase and a metadata.txt

### Windows Directory  

The user is prompted to choose a Parent Directory, this will generally be based on the end customer in the darkfiberoverpull directory.  
  
### Filegeodatabase  
  
Based on the requested info, a Filegeodatabase is created in the project directory.  
  
### metadata.txt file  

The metadata.txt file can be viewed before the script completes the geoprocessing steps.  This can be useful to determine any mistakes that may have been made.