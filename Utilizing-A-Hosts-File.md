## Hosts File
In Java 9+ there is a new feature to utilize a hosts file for dns resolution.  The hosts file is identical format to what a typical unix hosts file looks like in which each line starts with an IP Address (4 or 6) followed by a white space then a fully qualified name followed optionally by aliases.

### Sample Hosts file
```
127.0.0.1    localhost
10.0.0.1     server1.com
10.0.0.2     server2.com server2
10.0.0.3     server3
```

### DNSControl support for hosts file
DNSControl now supports hosts file resolution and brings this support to JDK 1.7 and 1.8.
Additionally, there are some differences to how this behaves than in JDK 9.  JDK 9 will use either the DNS servers defined or hosts file, if you pass a hosts file to the JVM then the hosts file and ONLY the hosts file will be used.

#### Resolution Priority in DNSControl
1. Find entry in hosts file.
2. Find if entry matches **_localhost_** or **_server name_** using network interfaces on the server
3. Query DNS servers based on either the routing configuration exists, or fall back to the server configured dns entries.
#### Support for the hosts file being on classpath or filesystem
DNSControl will check the classpath first then fall back to the filesystem when attempting to locate a hosts file.