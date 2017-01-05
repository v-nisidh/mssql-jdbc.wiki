MSSQL JDBC Driver supports "FIPS 140 Compliant Mode". For Oracle / Sun JVM one can look in [FIPS 140 Compliant Mode for SunJSSE](https://docs.oracle.com/javase/7/docs/technotes/guides/security/jsse/FIPS.html) section provided by Oracle to configure FIPS enabled JVM. 

**Prerequisite**:
* FIPS configured JVM
* Appropriate SSL Certificate.
* Appropriate policy files. 
* Appropriate Configuration Parameters. 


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
In order to connect MSSQL Server in FIPS mode you need valid SSL Certificate. One should install or import it in Java Key Store on client machine (JVM) where FIPS is enabled. If you did not import / install appropriate certificate then you can not connect to SQL Server as Secure connection can not be made.

### Importing SSL Certificate in Java KeyStore:
For FIPS most of time you need to import certificate (.cert) to either PKCS or provider specific format. 
By using following snippet one can import certificate and store it in working directory with appropriate KeyStore format.

````
	public void saveGenericKeyStore(String provider, String trustStoreType, String certName, String certPath) throws KeyStoreException, CertificateException, NoSuchAlgorithmException, NoSuchProviderException, IOException {
		KeyStore ks = KeyStore.getInstance(trustStoreType, provider);
		FileOutputStream os = new FileOutputStream("./MyTrustStore_" + trustStoreType);
		ks.load(null, null);
		ks.setCertificateEntry(certName, getCertificate(certPath));
		ks.store(os, TRUST_STORE_PASSWORD.toCharArray());
		os.flush();
		os.close();
	}

	private Certificate getCertificate(String pathName) throws FileNotFoundException, CertificateException {
		FileInputStream fis = new FileInputStream(pathName);
		CertificateFactory cf = CertificateFactory.getInstance("X.509");
		return cf.generateCertificate(fis);
	}

````
Here TRUST_STORE_PASSWORD is your password for Java KeyStore. 

In following example, we are importing Azure SSL Certificate in PKCS12 format with BouncyCastle Provider. Certificate will be imported in working directory having name _MyTrustStore_PKCS12_ by calling following snippet.

` saveGenericKeyStore(BCFIPS, PKCS12, "SQLAzure SSL Certificate Name", "SQLAzure.cer"); `

## Appropriate policy files: 
For some FIPS Provider we need unrestricted Policy jars. In such case for Sun / Oracle one can download Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files from download section. 

## Appropriate Configuration Parameters: 
We need to pass following connection properties in order to run MSSQL JDBC Driver in FIPS Compliant mode. 

**New Properties**: 

|Property|Type|Default|Description|
|---|---|---|---|
|trustStoreType|String|JKS|For FIPS mode set trust store type either PKCS12 or type defined by FIPS provider |
|fipsProvider|String|null|FIPS provider configured in JVM. eg. BCFIPS or SunPKCS11-NSS |


**Old Properties**: 

|Property|Type|Default|Description|
|---|---|---|---|
|encrypt|boolean ["true'/"false"]|"false"|For FIPS enabled JVM encrypt property should be **true**|
|TrustServerCertificate|boolean ["true'/"false"]|"false"|For FIPS we need to validate certificate chain, so we should use **"false"** value for this property. |
|trustStore|String|null|Your Java Keystore file path where you imported your certificate. If you install certificate on your system then no need to pass anything. It will pickup from your cacerts or jssecacerts files.|
|trustStorePassword|String|null|The password used to check the integrity of the trustStore data.|

