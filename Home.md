
### **Usage of SIEM Tool**

* Log Analysis

* Security Investigation

* Log Monitoring and perform Incident Response

* Customized Dashboards can be created to analysis and investigate Logs

* Analyze data through patterns in a Analytical Manner


### **Components of SIEM Tool:**

* Forwarders: Collect Data from various sources and send it to Splunk Indexer

* Indexers: Store and Index the data for fast search and monitoring purpose

* Search Head: Interface for users to search, visualize, and analyze data.

* Splunk Apps/ Add-on: Plugin can be added for specific task

* Deployment Server: Manages configurations and updates across multiple Splunk Instances


### **Architecture of SIEM Tool:**

* Forwarders - collect data from sources.

* Indexers - store and index the data.

* Search Heads - provide the interface for users to interact with and analyze the indexed data.


### **Advantages:**

* Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.

* Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.

* Can add multiple Plug-ins so we can create our own customized dashboards

* Search Capabilities - Powerful search language (SPL) for complex queries and analytics.

* Large community support and numerous pre-built apps and integrations.


### **Disadvantages:**

* Licensing costs can be significant for large-scale deployments.

* Setting up and maintaining Splunk in a distributed environment can be complex.

* Requires significant hardware resources, especially for large deployments.

* There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.



### **Features:**

* Search Processing Language (SPL): Allows complex querying and analysis.

* Customized Dashboards: Enables creation of customizable visualizations and dashboards.

* Machine Learning Toolkit: Allows predictive analytics and anomaly detection.

* Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).

* Security and Compliance: Provides features for securing data and meeting compliance requirements.




**_Configuration and Installation_**

_Install Splunk Enterprise on your host OS (windows, kali Linux , Mac)_

_After Installing setup with Username and Password in Splunk Enterprise_


![image](https://github.com/adithya-9801/Splunk/assets/103358857/44ba7fe3-5b6d-4249-8d3f-3c6e1403faaa)



_Go to Settings and Configure the universal forwarder to send data to the Splunk Enterprise indexer by adding a new recieving port as 9997_


![image](https://github.com/adithya-9801/Splunk/assets/103358857/eeec1764-5f2e-4605-8341-8d501d9e22a7)


![image](https://github.com/adithya-9801/Splunk/assets/103358857/8d733f2e-0eab-475d-a90b-640d7bfd3146)


_Install universal forwarder in kali_

![image](https://github.com/adithya-9801/Splunk/assets/103358857/6c790492-f469-4b30-ada7-876c6d249d2c)


![image](https://github.com/adithya-9801/Splunk/assets/103358857/021c4b5e-c35f-43c4-82e1-608dd037832b)

`change the directory /opt/splunkforwarder/bin `

![image](https://github.com/adithya-9801/Splunk/assets/103358857/a7103078-76af-45ce-a0b4-ee71007631f0)

_configure splunk:_

![image](https://github.com/adithya-9801/Splunk/assets/103358857/ea7f9cad-2769-4e6b-91bc-ca3a567e899a)

![image](https://github.com/adithya-9801/Splunk/assets/103358857/77b280e2-05d5-4a0b-a991-a312da0da018)

Add the forward server and deploy and set deploy poll by entering the above commands:

`sudo ./splunk add forward-server 10.11.139.58:9997`

 `sudo ./splunk set deploy-poll 10.11.138.215:8089`


Then restart the splunk service:

![image](https://github.com/adithya-9801/Splunk/assets/103358857/5ec200ab-4213-4620-9a99-446f601b1c7c)


![image](https://github.com/adithya-9801/Splunk/assets/103358857/fafdff84-2d3f-4684-9c5d-79c33e6ea3d7)

_Add the directory /var/log so that the splunk has access to the logs._


_In splunk enterprise dashboard navigate the search and reporting section_

![image](https://github.com/adithya-9801/Splunk/assets/103358857/6ed44c77-d30e-4274-bd4b-24702078c779)

![image](https://github.com/adithya-9801/Splunk/assets/103358857/07e91355-3e53-4bfa-8552-7263ffe3c818)


**_In the search and reporting section we can view the logs with respect to various categories such as real-time , last 24 hours etc_**


**_In the meantime we have installed the necessary packages of the tool called "tree" and we are going to check whether this has impacted the log or not._**

**_If we need to view the entire logs of a system then enter `index="main"` in the search section._**

![image](https://github.com/adithya-9801/Splunk/assets/103358857/2c6a8234-8524-4167-9109-5155892e5460)

_And it is evident from the below screenshot the installation of the tool "tree" has been reflected in the log._

![image](https://github.com/adithya-9801/Splunk/assets/103358857/f822e32c-a514-44ee-869f-d4ac0797d1a4)
 




















