Users will be able to define and setup SFTP connection parameters, providing login and connection information from a form. Then files will be retrieved from SFTP and can be utilized for any use case.

<img width="513" alt="connection main form" src="https://user-images.githubusercontent.com/37150799/207942133-00ed2973-9a10-424a-9e14-cb4f9c2e682a.png">

User settings will be stored in a ConnectionParameters table. When the SFTP function is ran, a dialog will open allowing users to select the connection info needed for the chosen process and will allow running in batch.

<img width="387" alt="dialog" src="https://user-images.githubusercontent.com/37150799/207942736-5d962439-7cf0-4a77-a7d9-75c67562dfd3.png">

# Connection Parameter Objects

## Connection Parameters Table

This table will store any connection parameter information, allowing users to setup multiple connections. This can be customized per any use case needed with additional fields for any additional connection parameters desired.

<img width="235" alt="connection parameters table" src="https://user-images.githubusercontent.com/37150799/207944344-c31f308c-494d-4e25-8362-4237ce4588b9.PNG">

* ConnectionId, string: The Id of these parameters, the user will select this when choosing what parameters to use.

* Description, string: Describes what these parameters are for.

* FileTransferDirection, enum: Specifies inbound or outbound file transfer for these parameters.

* Folder, string: The SFTP folder path for the files to be pulled from / placed in (ex. '/outbound/ExampleFolder').

* SuccessNotification, string: Email address to send to upon successful file transfer (leave blank if no success emails desired).

* FailureNotification, string: Email address to send to upon failed file transfer (leave blank if no failed emails desired).

* SFTPPort, integer: Port to connect to SFTP with.

* SFTPConnection, string: URL to connect to SFTP with.

* SFTPPassword, string: Password to connect to SFTP with.

* SFTPUserId, string: Username to connect to SFTP with.

* FailedFolder, string: SFTP folder location to move files to upon failed file transfer (leave blank if no failed folder location desired).

* ProcessedFolder, string: SFTP folder location to move files to upon successful file transfer (leave blank if no successful folder location desired).

Some more specifications on the table:

### Connection Id EDT

This will represent the selected connection parameter the user chooses. It will have a relation to the ConnectionId in the ConnectionParameters table.

<img width="392" alt="connection parameter EDT" src="https://user-images.githubusercontent.com/37150799/207944103-c86d48aa-86ae-4dcc-9b3a-87076c7419dc.png">

### File Transfer Direction Enum

Allows the user to select if this connection type is meant for inbound or outbound data.

<img width="210" alt="file transfer direction enum" src="https://user-images.githubusercontent.com/37150799/207944178-b8d502c7-fec5-4cfa-adf1-6a6b66154874.png">

### SFTP Password

The SFTPPassword field should extend the built in EncryptedField EDT. This will allow us to store the password in SQL encrypted. See [here](https://daxonline.org/1745-how-to-store-encrypted-passwords-in-d365fo.html) for more info on creating and using an encrypted field.

<img width="267" alt="SFTP password" src="https://user-images.githubusercontent.com/37150799/207944245-67a29261-f36a-4139-8a98-58ce1f792ccd.PNG">

### Folder Type Enum

This enum won't be assigned to any of the fields in our table but will be used for processing. It can be passed in to tell a function whether to use the processed folder or the failed folder (see the moveFile function in the code section below for example).

<img width="154" alt="folder type" src="https://user-images.githubusercontent.com/37150799/207949770-baf31883-c815-440c-bb71-5e65355e3a95.PNG">

## Main form

The main form for connection parameters can look similar to this:

<img width="513" alt="connection parameters main form" src="https://user-images.githubusercontent.com/37150799/207943100-db0d40f3-6cf7-4dd4-a1b3-c24244a64bc7.png">

This allows the user to create a parameter id, description, and file transfer direction from the overview tab, and set the specifications in the details tab:

<img width="519" alt="connection parameters details" src="https://user-images.githubusercontent.com/37150799/207945086-01321ceb-6df3-486d-b3ff-727f90402b4f.png">

The form in Visual Studio looks like this:

We add the ConnectionInfo table as a datasource on the form:

<img width="251" alt="form datasources" src="https://user-images.githubusercontent.com/37150799/207944634-a6f81f54-f748-4ec2-9801-afb2d5a0592c.PNG">

Then create the overview tab page:

<img width="317" alt="form overview" src="https://user-images.githubusercontent.com/37150799/207944656-2e9794e1-7177-4709-a22f-9924f1d1cd76.PNG">

And the details tab page:

<img width="388" alt="form details" src="https://user-images.githubusercontent.com/37150799/207944688-c07f3405-dcfe-4e43-8f40-d6f0bef0ecc1.PNG">


***


# Dialog & RunBase Class

See [Custom Dialog Class, Batch Job Class, & Remembering Parameters](https://github.com/arp6333/xplusplus/wiki/Custom-Dialog-Class,-Batch-Job-Class,-&-Remembering-Parameters) for more info on dialog / batch class creation.

This functionality utilizes .NET for creating and running the SFTP code.

Using:

```C#
using Microsoft.Azure;
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlobContainer;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlockBlob;
using Microsoft.WindowsAzure.Storage.File;
using Renci.SshNet;
using Renci.SshNet.Common;
using Renci.SshNet.SftpClient;
```

At the top of the class - Connection Parameter Dialog object, to allow the user to set the SFTP connection info; then the dialog method to create the connection parameter selector:

```C#
// Packed variables
int                     dummy;
// ConnectionParam for the user to select the needed connection
ConnectionParam         connParam;

// Dialog field for ConnectionParam
DialogField             dlgConnParam;

// ConnectionParameters table to retrieve the user selected params
ConnectionParameters    connectionParameters;

#define.CurrentVersion(2)
#localmacro.CurrentList
    dummy,
    connParam
#endmacro


...


/// <summary>
/// Adds fields to the dialog box.
/// </summary>
/// <returns>The dialog box box.</returns>
public Object dialog()
{
    DialogRunbase dialog;

    //Setup the dialog
    dialog = super();
    dialog.caption("@Label:dataImportAuto");

    // Create the selector for the SFTP connection parameters
    dlgConnParam = dialog.addField(extendedTypeStr(ConnectionParam), "@Label:connParam");
    if (connParam)
    {
        dlgConnParam.value(connParam);
    }

    return dialog;
}
```

In the run method:

```C#
/// <summary>
/// Runs the SFTP process.
/// </summary>
public void run()
{
    System.Collections.IEnumerable  files;
    System.Collections.IEnumerator  fileEnumerator;
    str                             fileName, emailSubject, emailBodyFileError;
    Email	                    userEmail;
    Renci.SshNet.Sftp.SftpFile      file;

    fileDirectory        = new List(Types::AnyType);
    connectionParameters = ConnectionParameters::find(connParam);
    userEmail	         = SysEmailParameters::find().SMTPUserName;
    
    // Verify correct direction (inboud vs outbound)
    if (connectionParameters.FileTransferDirection != FileTransferDirection::Inbound)
    {
        throw error ("@Label:inboundDirectionError");
    }

    // Create the connection info object
    var connectionInfo = new ConnectionInfo(
        connectionParameters.SFTPConnection,
        connectionParameters.SFTPPort,
        connectionParameters.SFTPUserId,
        new PasswordAuthenticationMethod(
            connectionParameters.SFTPUserId, 
            connectionParameters.SFTPPassword
        )
    );

    // Get the file via SFTP
    using (SftpClient sftp = new SftpClient(connectionInfo))
    {
        try
        {
            sftp.Connect();

            // Check our folder exists on the SFTP server
            if (!sftp.Exists(fileIntegrationParm.Folder))
            {
                throw error(strFmt("@Label:folderError", fileIntegrationParm.Folder));
            }

            files          = sftp.ListDirectory(fileIntegrationParm.Folder, null);
            fileEnumerator = files.GetEnumerator();

            while (fileEnumerator.MoveNext())
            {
                try
                {
                    file     = fileEnumerator.Current;
                    fileName = strReplace(file.Name, '"', '');

                    //this.fileExtensionValidation(fileName); // Optional: validate the extension of the file is correct here

                    // Read file contents
                    using (var fileStream = sftp.OpenRead(fileName))
                    {
                        // Whatever you need to do with the file, do it here using the file stream
                        ...
                    }
                    
                    // Move file to processed location, or delete file (if needed by your use case)
                    if (connectionParameters.ProcessedFolder)
                    {
                        this.moveFile(sftp, FolderType::Processed, fileName);
                    }
                    else
                    {
                        sftp.DeleteFile(file);
                    }
                }
                catch
                {
                    ex = CLRInterop::getLastException().GetBaseException();

                    // Move file to failed location (if needed by your use case)
                    if (connectionParameters.FailedFolder)
                    {
                        this.moveFile(sftp, FolderType::Failed, fileName);
                    }

                    // Send email notification alerting of failure (if needed by your use case)
                    if (userEmail)
                    {
                        emailSubject	   = strFmt("@Label:fileErrorSubject", fileName);
                        emailBodyFileError = strFmt("@Label:fileErrorBody", fileName, ex.Message);

                        // Send email here
                    }
                    
                    Message::Add(MessageSeverity::Error, strFmt("@Label:fileError", fileName, ex.Message));
                }
            }
        }
        catch
        {
            ex = CLRInterop::getLastException().GetBaseException();
            throw(ex);
        }
        finally
        {
            sftp.Disconnect();
        }
    }
}
```

Helper methods:

```C#
/// <summary>
/// Moves a file to another folder via SFTP.
/// </summary>
/// <param name = "sftp">SFTP connection to use.</param>
/// <param name = "folderType">Which folder the file will be moved to.</param>
/// <param name = "fileName">Name of the file to move.</param>
public static void moveFiles(SftpClient sftp, FolderType folderType, str fileName)
{
    str toFolder = connectionParameters.ProcessedFolder;
    
    if (folderType == FolderType::Failed)
    {
        toFolder = connectionParameters.FailedFolder;
    }

    if (!sftp.Exists(toFolder))
    {
        throw error(strFmt("@Label:FolderDoesNotExist", toFolder));
    }

    str fromfile = connectionParameters.Folder + @"/" + fileName;
    str tofile   = toFolder + @"/" + fileName;

    sftp.RenameFile(fromfile, tofile);
}

// Optional method to verify the file extension:

/// <summary>
/// Verify the file has the correct file extension
/// </summary>
/// <param name = "fullFileName">File name to verify.</param>
public void fileExtensionValidation(str fullFileName)
{
    // Desired file extension:
    str extension = 'xml';

    // Actual file extension:
    str actualFilePath, fileName, fileExtension;
    [actualFilePath, fileName, fileExtension] = fileNameSplit(fullFileName);

    // Compare file extensions
    if (strLwr(fileExtension) != extension)
    {
        throw Error (strFmt("@Label:invalidFileExtension", fileExtension, extension));
    }
}
```