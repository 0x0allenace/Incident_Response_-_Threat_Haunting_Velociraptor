# Velociraptor Incident Response Use Cases

This walkthrough demonstrates how to use **Velociraptor** for incident response during a Mimikatz infection.  


## 📌 Scenario
An alert was triggered for **Mimikatz** on the `wrk-price` VM.  
Your tasks are to:
1. Quarantine the infected machine.  
2. Retrieve the malware for analysis.  
3. Search across the network for other instances of Mimikatz.

![Scenario](images/Scenario.png)  

## 🛑 Step 1: Respond to the Alert
You receive the following alert from **Wazuh**:

![wazuh-mimikatz-alert](images/wazuh-mimikatz-alert.png)

Quarantine the host `wrk-price` in Velociraptor:  
- Navigate to the **Client tab**.  
- Select the **Quarantine** button.  

![velociraptor-quarantine-button](images/velociraptor-quarantine-button.png)

A popup will appear. Add a reason for quarantining and confirm.  

![velociraptor-quarantine-popup](images/velociraptor-quarantine-popup.png)

Once quarantined, the client icon updates to reflect its status:  

![velociraptor-client-quarantined](images/velociraptor-client-quarantined.png)


## 📂 Step 2: Collect the Malware Sample
Using **VFS**, navigate to the **Downloads** folder where Mimikatz was reported.  

![velociraptor-vfs-downloads](images/velociraptor-vfs-downloads.png)

Collect `mimikatz.exe` to your Velociraptor server (note: Velociraptor server is Linux; Mimikatz runs only on Windows).  

![velociraptor-collect-mimikatz](images/velociraptor-collect-mimikatz.png)

When collection is complete, download the file:  

![velociraptor-download-sample](images/velociraptor-download-sample.png)

Verify in the `Downloads` directory that Mimikatz was retrieved.  

![velociraptor-sample-retrieved](images/velociraptor-sample-retrieved.png)

### 🔍 Step 3: Hash & Verify
Get the SHA256 hash of the file:

sha256sum mimikatz.exe

![Hash](images/Hash.png)

**Result:** Confirmed as **Mimikatz**. 

![VirusTotal Mimikatz Detection](images/virustotal_mimikatz_detection.png)

### 🌐 Step 4: Hunt Across the Network
Since the alert is a **true positive**, check for the presence of the file across other systems.

1. Create a new **hunt**.

![New Haunt](images/New_Haunt.png)

2. Assign a **tag** and **description**, ensuring it runs across all clients.

3. Select the artifact: `Windows.Search.FileFinder`.

![New Tag](images/New_Tag.png)
  
4. Configure search parameters:  
   - Provide the path where the file was found on `wrk-price`.
  
   - Use double wildcards `**` for recursive search.
  
 ![Velociraptor Hunt Configuration](images/velociraptor_hunt_configuration.png)

- Leave default settings for **Specify Resources** and continue to **Review**.

![Specify Resources](images/Review.png)

- Launch the hunt and start execution.  

![Velociraptor Hunt Launch](images/Launch.png)  

- After a few seconds, the hunt completes across two clients (**note:** `wrk-price` is still quarantined). 

![Velociraptor Hunt Results](images/velociraptor_hunt_results.png)

### 📊 Step 5: Review Hunt Results
Open the **Notebook** tab for quick results review.  

The results confirm:  
- Mimikatz was also detected on **wrk-colby**.  

![Velociraptor Notebook Review](images/velociraptor_notebook_review.png)

### ✅ Next Steps
- Quarantine **wrk-colby**.  
- Clean the system.  
- Analyze logs from both **wrk-colby** and **wrk-price** for persistence, lateral movement, and exfiltration attempts.  