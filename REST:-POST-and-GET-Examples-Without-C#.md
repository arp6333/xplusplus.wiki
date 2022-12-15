For making REST calls in x++, we are going to utilize some .NET capabilities. See [here](https://msdax.wordpress.com/2018/04/30/ax-2012-call-restful-api-using-basic-authentication-x-dynamics-ax-2012/) for more helpful notes on REST in x++. Full code at the bottom of the guide.

Using:

```C#
using Microsoft.Azure;
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlobContainer;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlockBlob;
using Microsoft.WindowsAzure.Storage.File;
```

First, I will show a Get example. Retrieving a key's value from an API is a common use case for a Get request. A Bearer Token is commonly needed to make Get requests so I have included it as a method parameter (but the parameters can be adjusted to any use case you have).

```C#
/// <summary>
/// The <c>Rest</c> class handles helper methods for REST actions.
/// </summary>
class Rest
{
    /// <summary>
    /// REST Get example.
    /// </summary>
    /// <param name = "uri">URI to make the REST request to.</param>
    /// <param name = "keyName">Name of the key to retrieve.</param>
    /// <param name = "bearerToken">Bearer Token to make the REST request.</param>
    /// <returns>Value of a key, or error message on failure.</returns>
    public str getExample(str uri, str keyName, str bearerToken)
    {
        str                        value;
        System.Net.HttpWebRequest  request;
        System.Net.HttpWebResponse response;
        System.Text.Encoding       utf8;
        System.Exception           ex;

        try
        {
            // Assert our permissions and create the Web Request
            System.Net.WebHeaderCollection httpHeader = new System.Net.WebHeaderCollection();
            new InteropPermission(InteropKind::ClrInterop).assert();
            utf8    = System.Text.Encoding::get_UTF8();
            request = System.Net.WebRequest::Create(uri);

            // Pass in any headers here
            // A common header is Authorization which tells the API we have permission to make a request to it
            // Put any string value needed here where the first parameter is the key and the second parameter is the value
            httpHeader.Add("Authorization", bearerToken);
            request.set_Headers(httpHeader);

            // We are making a GET request
            request.Method = "GET";

            // Retrieve the response
            response = request.GetResponse();
            using (System.IO.Stream       responseStream = response.GetResponseStream())
            using (System.IO.StreamReader streamRead     = new System.IO.StreamReader(responseStream))
            {
                // Read the entire response which comes in as json
                str json = streamRead.ReadToEnd();

                // Extract the value we want from json
                value = this.extractKey(json, keyName);
            }
        }
        catch
        {
            ex    = CLRInterop::getLastException().GetBaseException();
            value = ex.get_Message();
        }

        return value;
    }
```

Wondering what that extractKey function is? Sadly, x++ doesn't have built in JSON functionality so we will do a little hacking to get the key we want from JSON. The JSON output will look something like this:

```json
{
    "key1":"value1",
    "key2":"value2"
}
```

In this example, I want the value of the 'key1' key ("value1"). 

<img width="122" alt="json1" src="https://user-images.githubusercontent.com/37150799/207971001-9834a4e3-06d5-43a6-bb7b-6a9df741b7c5.PNG">

This means we want to search for any text that is in between "key1":" and " (the ending quote after 'value1').

<img width="122" alt="json2" src="https://user-images.githubusercontent.com/37150799/207971017-c892f98f-68c4-47e4-aa09-8726315b083e.PNG">

We are going to manually find the 'key1' key using strScan which scans the given string for the given input text. Our input string will be the entirety of the JSON, our string we are looking for will be '"key1":"', and we want to search the entirety of the JSON string from start (0) to end (strLen(json)). We have to be cautious here in x++, as with most programming languages, special characters like quotes (") are lost in strings, so we use a backslash to indicate we want a literal quotation mark in the string:

```C#
str key     = "\"key1\":\"";
int strFrom = strScan(json, key, 0, strLen(json));
```

This gives us an integer value of the location of the very first quotation mark before 'key1'

<img width="122" alt="json3" src="https://user-images.githubusercontent.com/37150799/207971037-1cff6edd-24d9-4fa2-a54d-ff430471a1e1.PNG">

But we don't want the beginning of the key, we want the end of the key. So we will add the length of the key to put us at the start of the value.

```C#
strFrom = strFrom + strLen(key);
```

<img width="122" alt="json4" src="https://user-images.githubusercontent.com/37150799/207971045-b9c5a437-82c9-4315-87c7-04e67d3d01b2.PNG">

Now that we have the location of the beginning of the key's value, we need the end of it. If the key is the last key in the JSON string, it will end with a quotation mark and a closing bracket ("}). Otherwise, it will end with a quotation and a comma (",).

<img width="122" alt="json5" src="https://user-images.githubusercontent.com/37150799/207971058-3d9b580a-783f-41a9-9b22-8cef4531407a.PNG">

We will strScan the entirety of the JSON for our closing string (",), starting from the strFrom value we just retrieved, and searching the entire length of the JSON (strLen(json)). If we fail to find it, run the same search but for the ending string ("}).

```C#
int strTo = strScan(json, "\",", strFrom, strLen(json));
// If strTo is 0, it means the closing '",' was not found, making this the last record - search for '"}' instead
if (strTo == 0)
{
    strTo = strScan(json, "\"}", strFrom, strLen(json));
}
```

Then, we will subtract the 'to' value from the 'from' value to get the length of the key's value:

```C#
int length = strTo - strFrom;
```

Finally, with the string to and string from values obtained, we can create a substring of the key's value:

```C#
value = subStr(json, strFrom, length);
```

This creates a substring from the entire JSON starting at the from position (the 'v' in 'value1'), with the length of the value.

<img width="597" alt="json6" src="https://user-images.githubusercontent.com/37150799/207971077-ffe6afad-a50a-4524-98ac-496929b945d3.PNG">

This can be used to retrieve any key's value, just replace the 'key1' in the 'str key' variable with any key-value you are looking to pull.

With all of that combined, this will be the full helper method:

```C#
/// <summary>
/// Extract a key's value from the provided JSON.
/// </summary>
/// <param name = "json">JSON to search in.</param>
/// <param name = "keyName">Name of the key to retrieve the value for.</param>
/// <returns>Value of the key.</returns>
public str extractKey(str json, str keyName)
{
    // Format the key
    str keyNameFormatted = "\"" + keyName "\":\"";
    // Extract the value we want from json
    int strFrom = strScan(json, keyNameFormatted , 0, strLen(json)) + strLen(keyNameFormatted);
    int strTo   = strScan(json, "\",", strFrom, strLen(json));
    if (strTo == 0)
    {
        // Remove closing json ("}) from the access token if it is the last record
        strTo = strScan(json, "\"}", strFrom, strLen(json));
    }

    int length = strTo - strFrom;

    return subStr(json, strFrom, length);
}
```

Continuing from where we left off is a Post example. Retrieving a bearer token from an API is a common use case for a Post request for example. A Client ID and Client Secret are commonly needed to make Post requests so I have included them as method parameters (but the parameters can be adjusted to any use case you have).

```C#
    /// <summary>
    /// REST Post example.
    /// </summary>
    /// <param name = "uri">URI to make the REST request to.</param>
    /// <param name = "keyName">Name of the key to retrieve.</param>
    /// <param name = "clientID">Client / Application ID.</param>
    /// <param name = "clientSecret">Client Secret to access the API.</param>
    /// <returns>Value of a key, or error message on failure.</returns>
    public str postExample(str uri, str keyName, str clientID, str clientSecret)
    {
        str                        bearerToken, scope;
        System.Net.HttpWebRequest  request;
        System.Net.HttpWebResponse response;
        System.Text.Encoding       utf8;
        System.Exception           ex;

        try
        {
            // Assert our permissions and create the Web Request
            new InteropPermission(InteropKind::ClrInterop).assert();
            utf8    = System.Text.Encoding::get_UTF8();
            request = System.Net.WebRequest::Create(uri);

            // Pass in headers here - but you may not have any for a Post request
            // See the getExample method for an example, but they can be added like this:
            //System.Net.WebHeaderCollection httpHeader = new System.Net.WebHeaderCollection();
            //httpHeader.Add("Key", "Value");
            //request.set_Headers(httpHeader);

            // We are making a POST request
            request.Method      = "POST";
            // Content type should be whatever you are expecting to receive; look at your API's docs on what it might be
            request.ContentType = "application/x-www-form-urlencoded";

            using (System.IO.Stream streamWriter = request.GetRequestStream())
            {
```

Next, we want to create our parameters to be passed in. We will pass them in as a string of data in the format:

```c#
key1=value1&key2=value2&key3=value3 ....
```

Use your API docs for what parameters need to be passed in. In this example, the keys I need are grant_type, client_id, client_secret, and scope (removed for the example).

```C#
                // Pass in parameters
                str data = @"grant_type=client_credentials&client_id=" + clientID + @"&client_secret=" + clientSecret + @"&scope=PutScopeHere";
                
                // Now we need to convert our parameters into bytes to and write it to the request stream
                System.Byte[] bytes = utf8.GetBytes(data);
                streamWriter.Write(bytes, 0, bytes.get_Length());
                streamWriter.Flush();

                // Retrieve the response
                response = request.GetResponse();
                using (System.IO.Stream       responseStream = response.GetResponseStream())
                using (System.IO.StreamReader streamRead     = new System.IO.StreamReader(responseStream))
                {
                    // Read the entire response which comes in as json
                    str json = streamRead.ReadToEnd();

                    // Extract the value we want from json
                    // This utilizes the same method as we did above in the Get example!
                    value = this.extractKey(json, keyName);

                    // For a bearer token, it needs to begin with the word 'Bearer'
                    //str bearerToken = "Bearer " + value;
                }
            }
        }
        catch
        {
            ex = CLRInterop::getLastException().GetBaseException();
            value = ex.get_Message();
        }

        return value;
    }

}
```

You can see how we can use both Get and Post calls individually, but also in conjunction with one another. Use the postExample method to retrieve a bearer token, then use the getExample method to retrieve a key's value using that bearer token. Of course this all depends on the REST request you are trying to make.

Full code:

```C#
using Microsoft.Azure;
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlobContainer;
using Microsoft.WindowsAzure.Storage.Blob.CloudBlockBlob;
using Microsoft.WindowsAzure.Storage.File;

/// <summary>
/// The <c>Rest</c> class handles helper methods for REST actions.
/// </summary>
class Rest
{
    /// <summary>
    /// REST Get example.
    /// </summary>
    /// <param name = "uri">URI to make the REST request to.</param>
    /// <param name = "keyName">Name of the key to retrieve.</param>
    /// <param name = "bearerToken">Bearer Token to make the REST request.</param>
    /// <returns>Value of a key, or error message on failure.</returns>
    public str getExample(str uri, str keyName, str bearerToken)
    {
        str                        value;
        System.Net.HttpWebRequest  request;
        System.Net.HttpWebResponse response;
        System.Text.Encoding       utf8;
        System.Exception           ex;

        try
        {
            // Assert our permissions and create the Web Request
            System.Net.WebHeaderCollection httpHeader = new System.Net.WebHeaderCollection();
            new InteropPermission(InteropKind::ClrInterop).assert();
            utf8    = System.Text.Encoding::get_UTF8();
            request = System.Net.WebRequest::Create(uri);

            // Pass in any headers here
            // A common header is Authorization which tells the API we have permission to make a request to it
            // Put any string value needed here where the first parameter is the key and the second parameter is the value
            httpHeader.Add("Authorization", bearerToken);
            request.set_Headers(httpHeader);

            // We are making a GET request
            request.Method = "GET";

            // Retrieve the response
            response = request.GetResponse();
            using (System.IO.Stream       responseStream = response.GetResponseStream())
            using (System.IO.StreamReader streamRead     = new System.IO.StreamReader(responseStream))
            {
                // Read the entire response which comes in as json
                str json = streamRead.ReadToEnd();
                // Extract the value we want from json
                value = this.extractKey(json, keyName);
            }
        }
        catch
        {
            ex    = CLRInterop::getLastException().GetBaseException();
            value = ex.get_Message();
        }

        return value;
    }

    /// <summary>
    /// REST Post example.
    /// </summary>
    /// <param name = "uri">URI to make the REST request to.</param>
    /// <param name = "keyName">Name of the key to retrieve.</param>
    /// <param name = "clientID">Client / Application ID.</param>
    /// <param name = "clientSecret">Client Secret to access the API.</param>
    /// <returns>Value of a key, or error message on failure.</returns>
    public str postExample(str uri, str keyName, str clientID, str clientSecret)
    {
        str                        value;
        System.Net.HttpWebRequest  request;
        System.Net.HttpWebResponse response;
        System.Text.Encoding       utf8;
        System.Exception           ex;

        try
        {
            // Assert our permissions and create the Web Request
            new InteropPermission(InteropKind::ClrInterop).assert();
            utf8    = System.Text.Encoding::get_UTF8();
            request = System.Net.WebRequest::Create(uri);

            // Pass in headers here - but you may not have any for a Post request
            // See the getExample method for an example, but they can be added like this:
            //System.Net.WebHeaderCollection httpHeader = new System.Net.WebHeaderCollection();
            //httpHeader.Add("Key", "Value");
            //request.set_Headers(httpHeader);

            // We are making a POST request
            request.Method      = "POST";
            // Content type should be whatever you are expecting to receive; look at your API's docs on what it might be
            request.ContentType = "application/x-www-form-urlencoded";

            using (System.IO.Stream streamWriter = request.GetRequestStream())
            {
                // Pass in parameters
                str data = @"grant_type=client_credentials&client_id=" + clientID + @"&client_secret=" + clientSecret + @"&scope=PutScopeHere";
                
                // Now we need to convert our parameters into bytes to and write it to the request stream
                System.Byte[] bytes = utf8.GetBytes(data);
                streamWriter.Write(bytes, 0, bytes.get_Length());
                streamWriter.Flush();

                // Retrieve the response
                response = request.GetResponse();
                using (System.IO.Stream       responseStream = response.GetResponseStream())
                using (System.IO.StreamReader streamRead     = new System.IO.StreamReader(responseStream))
                {
                    // Read the entire response which comes in as json
                    str json = streamRead.ReadToEnd();

                    // Extract the value we want from json
                    // This utilizes the same method as we did above in the Get example!
                    value = this.extractKey(json, keyName);

                    // For a bearer token, it needs to begin with the word 'Bearer'
                    //str bearerToken = "Bearer " + value;
                }
            }
        }
        catch
        {
            ex = CLRInterop::getLastException().GetBaseException();
            value = ex.get_Message();
        }

        return value;
    }
    
    /// <summary>
    /// Extract a key's value from the provided JSON.
    /// </summary>
    /// <param name = "json">JSON to search in.</param>
    /// <param name = "keyName">Name of the key to retrieve the value for.</param>
    /// <returns>Value of the key.</returns>
    public str extractKey(str json, str keyName)
    {
        // Format the key
        str keyNameFormatted = "\"" + keyName "\":\"";
        // Extract the value we want from json
        int strFrom = strScan(json, keyNameFormatted , 0, strLen(json)) + strLen(keyNameFormatted);
        int strTo   = strScan(json, "\",", strFrom, strLen(json));
        if (strTo == 0)
        {
            // Remove closing json ("}) from the access token if it is the last record
            strTo = strScan(json, "\"}", strFrom, strLen(json));
        }

        int length = strTo - strFrom;

        return subStr(json, strFrom, length);
    }

}
```