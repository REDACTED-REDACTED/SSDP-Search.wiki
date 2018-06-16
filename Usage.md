# Usage

## Preforming a Search
### Pre-requirements:
* [Add Jar to IDE](https://github.com/Dan-McL/SSDP-Search/wiki/Installation#installation)

### Request:
The request is the string that gets sent to `239.255.255.250:1900` where any SSDP enabled devices will listen for requests.  All MSEARCH requests start with the line `M-SEARCH * HTTP/1.1` this establishes the protocol and defines this as a MSEARCH.  Although the line says `HTTP/1.1` SSDP MSEARCH's are actually sent via the UDP protocol.  Unlike all other lines of the request, this line has a fixed position and must be the first line of the request.
	After this line you have to add all the required headers along with any desired optional ones:
#### Required Headers*:
* HOST - Field value contains the multicast address and port reserved for SSDP by Internet Assigned Numbers Authority (IANA). Value <B>MUST</B> be 239.255.255.250:1900.

	e.g. `HOST: 239.255.255.250:1900`
* MAN - Unlike the ST field value, the field value of the MAN header field is enclosed in double quotes; it defines the scope (namespace) of the extension. <B>MUST</B> be "ssdp:discover".

	e.g. `MAN: "ssdp:discover"`
* MX - Field value contains maximum wait time in seconds. MUST be greater than or equal to 1 and SHOULD be less than 5 inclusive. Device responses SHOULD be delayed a random duration between 0 and this many seconds to balance load for the control point when it processes responses. This value MAY be increased if a large number of devices are expected to respond. The MX field value SHOULD NOT be increased to accommodate network characteristics such as latency or propagation delay (for more details, see the explanation below). Specified by UPnP vendor. Integer. 

	e.g. `MX: 1`
* ST -  Field value contains Search Target. MUST be one of the following.

    `ssdp:all` - Search for all devices and services.

    `upnp:rootdevice` - Search for root devices only. 

    `uuid:device-UUID` - Search for a particular device.

    `urn:schemas-upnp-org:device:deviceType:ver` - Search for any device of this type where deviceType and ver are defined by the UPnP Forum working committee.

    `urn:schemas-upnp-org:service:serviceType:ver` - Search for any service of this type where serviceType and ver are defined by the UPnP Forum working committee.

    `urn:domain-name:device:deviceType:ver` - Search for any device of this typewhere domain-name (a Vendor DomainName), deviceType and ver are defined by the UPnP vendor and ver specifies the highest specifies the highest supported version of the device type. Period characters in the Vendor Domain Name MUST be replaced with hyphens in accordance with RFC 2141.

    `urn:domain-name:service:serviceType:ver` - Search for any service of this type. Where domain-name (a Vendor Domain Name), serviceType and ver are defined by the UPnP vendor and ver specifies the highest specifies the highest supported version of the service type. Period characters in the Vendor Domain Name MUST be replaced with hyphens in accordance with RFC 2141.

#### Optional Headers*:
* USER-AGENT - Specified by UPnP vendor. String. Field value MUST begin with the following “product tokens” (defined by HTTP/1.1). The first product token identifies the operating system in the form OS name/OS version, the second token represents the UPnP version and MUST be UPnP/1.1, and the third token identifies the product using the form product name/product version. For example, “USER-AGENT: unix/5.1 UPnP/1.1 MyProduct/1.0”. Control points MUST be prepared to accept a higher minor version number of the UPnP version than the control point itself implements. For example, control points implementing UDA version 1.0 will be able to interoperate with devices implementing UDA version 1.1.

	e.g. `USER-AGENT: unix/5.1 UPnP/1.1 MyProduct/1.0`

<p>*Header descriptions are quoted from the [UPnP 1.0 Device Arcitecture](http://www.upnp.org/specs/arch/UPnP-arch-DeviceArchitecture-v1.1.pdf)</p>

#### Request Formatting:
All lines of the request must be separated by a line break, in Java this is done with `\r\n` placed at the end of each line.  Also, all SSDP MSEARCH request should end in a blank line so the final line in the request should end in `\r\n\r\n`.

#### Making a Request:
You can make the request yourself or use the inbuilt method in the `SSDPSearch` class.  The `SSDPSearch.makeRequest(mx, st);` method returns a formatted response as a String.  The `MX` and `ST` can be changed by passing the method different arguments.  The function also has two other forms.  `SSDPSearch.makeRequest(mx, st, useragent);` allows you to add a user agent and `SSDPSearch.makeRequest(mx, st, additional);`  takes a `String` array and allows you to add any other headers.  The headers in the string array need to be in the format `feild: value` with no line break.  More information can be found in the Javadoc.

For example
```java
int mx = 2;
String st = SSDPSearch.SSDP_ALL; //"ssdp:all"
String request = SSDPSearch.makeRequest(mx, st);
```

### Sending the Request:
Once you have a request you need to send it to the address and port reserved for SSDP searches (239.255.255.250:1900).  This can simply be done with the `SSDPSearch.sendData(request)`.  Where `request` is the SSDP request outlined above.  This method needs to be within a try-catch block because it can throw exceptions if there are problems with the network.

For example
```java
try {
			
	SSDPSearch.sendData(request);
} catch(IOException e) {
			
	//Error Occurred
	e.printStackTrace();
}
```

### Receiving Responses
Once the request has been sent all SSDP enabled devices that match the ST of the request will respond to the search in a random time between 0 seconds and the amount of seconds specified in the MX of the request, this is to prevent network flooding.  This means that you need to listen for responses for the same length of time as you set in the MX in the request.  As well as this, in the `SSDPSearch.recieveData(timeout);` method which is used to listen for responses the timeout argument will determine the length of time in ms that the instance of the socket will listen for before timing out and throwing an exception (it is recommended that this value is less than the value of the MX so that the system is allowed to receive multiple responses).

For example
```java
long startTime = System.currentTimeMillis();
long endTime = startTime + 2000;
long currentTime = startTime;
//Stores any responses
ArrayList<String> responses = new ArrayList<>();
//While Loops Runs for 2 seconds (MX value)
while (currentTime < endTime) {
				
	try {
		//The listener will listen for 1 second before giving up
		String response = SSDPSearch.recieveData(1000);
		responses.add(response);
	}catch(IOException e) {
					
		e.printStackTrace();
	}
		//Updates the time value
		currentTime = System.currentTimeMillis();
}
```

### Full Code for SSDP MSEARCH
```java
int mx = 2;
String st = SSDPSearch.SSDP_ALL;
String request = SSDPSearch.makeRequest(mx, st);
try {
			
	SSDPSearch.sendData(request);
			
	long startTime = System.currentTimeMillis();
	long endTime = startTime + 2000;
	long currentTime = startTime;
	//Stores any responses
	ArrayList<String> responses = new ArrayList<>();
	//While Loops Runs for 2 seconds (MX value)
	while (currentTime < endTime) {
				
		try {
			//The listener will listen for 1 second before giving up
			SSDPSearch.recieveData(1000);
			responses.add(response);
		}catch(IOException e) {
					
			e.printStackTrace();
		}
		//Updates the time value
		currentTime = System.currentTimeMillis();
	}
		
} catch(IOException e) {
			
	//Error Occurred
	e.printStackTrace();
}
```

## Parsing Responses

Once you have stopped listening for SSDP responses you need to parse the ones that you received.  The `SSDPResponse` class will help you with this as it automatically sorts all the header values into variables in the class that can be called with get methods e.g `getLocation()`

For example

```java
for(String response:responses) {
	SSDPResponse res = new SSDPResponse(response);
	System.out.println(res.getLocation());
}
```

This code will work through an array list of responses and print out each one's location value.  However, this applies to any standard header value. (What each header value purpose is can be found in the [UPnP 1.0 Device Arcitecture](http://www.upnp.org/specs/arch/UPnP-arch-DeviceArchitecture-v1.1.pdf) and in the Javadoc.)

List of headers that can be parsed with this class:

* getCacheControl();
* getDate();
* getEXT();
* getLocation();
* getServer();
* getSearchTarget();
* getUniqueSerialNumber();
* getBootID();
* getConfigID();
* getSearchPort();

Although most of the above header values are required by the standard to be set not all devices follow the standard so it is good to have your code be able to handle a null return.

If you need more flexibility in the parsing of the responses you can always do it manually and the `SSDPResponse.headers` variable contains a map of all the request variables and their values.

Here we run the entire search process 5 times.  This may not be nesicary but increases the chances of finding all devices.

## Full Example code for send MSEARCH and parsing responses
```java
package com.dan.ssdp;

import java.io.IOException;
import java.util.ArrayList;

public class Example {
	
	static ArrayList<String> responses;
	
	public static void main(String[] args) {
		
		for(int i = 0; i<5;i++) {
			search();
		}
	}
	
	public static void search() {
		
		//Send Search and Receive Responses
		int mx = 2;
		String st = "ssdp:all";
		String request = SSDPSearch.makeRequest(mx, st);
		try {
			
			//Sends request and takes time stamp
			SSDPSearch.sendData(request);
			long startTime = System.currentTimeMillis();
			long endTime = startTime + 2000;
			long currentTime = startTime;
			responses = new ArrayList<>();
			
			//While Loops Runs for 2 seconds (MX value)
			while (currentTime < endTime) {
					
				try {
					//The listener will listen for 1 second before timing out
					String response = SSDPSearch.recieveData(1000);
					responses.add(response);
				}catch(IOException e) {
					System.out.println(".");
				}
				//Updates the time value
				currentTime = System.currentTimeMillis();
			}
				
		} catch(IOException e) {
				
			//Error Occurred
			e.printStackTrace();
		}
			
		//Parse Responses
		for(String response:responses) {
			SSDPResponse res = new SSDPResponse(response);
			
			//Response header values can be accessed with getters from the SSDPResponse class
			//This method is best if you are getting a header that is required in the response
			System.out.println(res.getServer());
			
			//This is another way to access header values.
			//The headers map will contain all the headers of the response
			//This method is best if you need to parse the value yourself 
			//or if the header isn't defined as a getter in the SSDPResponse class
			System.out.println(res.headers.get("location"));
		}
	}
}
```
