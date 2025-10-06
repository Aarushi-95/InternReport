
#Which project did I like and why ?  
 

<div align="left">
  <img src="image.png" alt="Glide Health Logo" width="300"/>
</div>


##Overview  

Glide Health is a US Healthcare project focused on oncology (cancer treatment). It facilitates the process where healthcare providers (doctors) send claims to insurance companies (payers). These claims include codes, timeframes, costs, and procedural data.  

##Medical Codes Used  
- **Diagnosis Code** – Represents the medical reason (e.g., fever)  
- **Procedure Code** – For procedures like medication or injections  

##Reverse Aging (Before Glide Health) 
When doctors send claims, insurance companies often delay by rejecting and requesting corrections. This loop continues until a claim is accepted. This process is known as *Reverse Aging*.  


**Example:**  
If an insurance company must reply in 15 days, they may reject the claim to delay payment. The doctor updates the claim and resubmits it. This back-and-forth continues until approval.  

Glide works between doctors and insurance companies to improve clean claim rates. 


Here is the reverse aging diagram:

```mermaid
flowchart TD
    A[Doctor Submits Claim] --> B[Insurance Company Receives Claim]
    B --> C{Claim Review}
    C -->|Approved| D[Payment Processed]
    C -->|Rejected| E[Request for Corrections]
    E --> F[Doctor Updates Claim]
    F --> G[Claim Resubmitted]
    G --> B
    
    style A fill:#90EE90
    style D fill:#90EE90
    style E fill:#FFB6C6
    style C fill:#FFE4B5
```


##Project Workflow  


```mermaid
flowchart TD
    A[Input Files] --> B[Parsing]
    B --> C[Data Cleaning]
    C --> D[Prediction Engine]
    D --> E[Output]
```

<!-- <div align="center">
  <img src="835_837_file_image.webp" alt="835:837 file image" width="400"/>
  <br/>
  <em>Figure 1: Workflow representation of 835 and 837 healthcare claim files</em>
</div>   -->


##Key Features  
- **Active Insights** – Highlights frequently denied claims  
- **Billing Quantity** – Tracks and reports actual vs. claimed medication usage  
- **Customer Distribution**  
  - **White Bag**: Customers of both Glide and McKesson  
  - **Brown Bag**: Customers only under Glide  


##After Glide Health

```mermaid
flowchart TD
    A[Doctor Submits Claim] --> B[Glide Health Validation & Prediction Engine]
    B --> C[Clean Claim Generated]
    C --> D[Insurance Company Receives Claim]
    D --> E{Claim Review}
    E -->|Approved First Time| F[Payment Processed Immediately]
    
    style A fill:#E6E6FA
    style B fill:#87CEEB
    style C fill:#98FB98
    style D fill:#E6E6FA
    style E fill:#FFE4B5
    style F fill:#90EE90
```

##Tools Used  
Django, SQL, AWS, Python, Manual Testing (QA)  

##Team Members  
- Jeetesh Sisodia – Project Manager  
- Harshit Chaubisa – Mid-Level DevOps  
- Riya Sharma – Junior Data Scientist  
- Dhawal Vijayvargiya – Junior DevOps  
- Varsha Rane – Junior QA  
- Rupal Soni – Junior DevOps  
- Mustafa Shahanshah – DevOps Lead  
- Sumit Kumar – Business Analyst  
- Dheeraj Kumar – Python Developer (Remote)  
- Manas Gandhi – Junior Python Developer  
- Bhagyesh Panchal – Data Engineer  
- Tarang – Python Developer (Remote)  
- Deepak Jha – Python Developer (Remote)  

##Why I Liked This Project  
- Real-world impact in healthcare and billing  
- Predictive billing helps reduce claim delays  
- End-to-end development by GKM IT  
- Successful acquisition by McKesson shows industry value  
- Exposure to historical healthcare data and predictive analytics  

---







