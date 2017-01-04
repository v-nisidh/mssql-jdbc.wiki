MSSQL supports "FIPS 140 Compliant Mode". For Oracle / Sun JVM one can look in [FIPS 140 Compliant Mode for SunJSSE](https://docs.oracle.com/javase/7/docs/technotes/guides/security/jsse/FIPS.html) section provided by Oracle to configure FIPS enabled JVM. 

**Prerequisite**:
* FIPS configured JVM
* Appropriate SSL Certificate.
* Appropriate policy files. 


## FIPS Configured JVM:

One can see [Validated FIPS 140-1 and FIPS 140-2 Cryptographic Modules](http://csrc.nist.gov/groups/STM/cmvp/documents/140-1/1401val2016.htm) page to see approved modules for FIPS Configuration. 

Vendor may have some additional steps to configure JVM with FIPS.

### Ensure your JVM is in FIPS Mode:
In order to ensure your JVM is FIPS enabled you can execute following function. 

````
public boolean isFIPS() throws Exception {
    Provider jsse = Security.getProvider("SunJSSE");
    return jsse != null && jsse.getInfo().contains("FIPS");
}
````

## Appropriate SSL Certificate:
In order to connect MSSQL Server in FIPS mode you need to install valid SSL Certificate. One should install it or import in Java Key Store. If you did not import / install your certificate then you can not connect to SQL Server as connection can not be made.

### Importing SSL Certificate in Java KeyStore:
 

