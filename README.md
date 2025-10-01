# microsoft-baseline-gap-analysis

🔹 Step 1: Prep Your Baseline Environment
I created a VM with the Windows Server 2022 disk image and corrected the NSG's settings to only allow an inbound RDP connection from the trusted analyst.

VM Creation:
<img width="1096" height="111" alt="Screenshot 2025-09-30 at 11 18 34 PM" src="https://github.com/user-attachments/assets/b9ca8777-de8c-4860-baf6-97b1de520a77" />

After configuring NSG inbound rule:
<img width="1129" height="355" alt="Screenshot 2025-09-30 at 4 09 40 PM" src="https://github.com/user-attachments/assets/34b14900-fd9e-49bc-b0e3-02153ac63d78" />

Next I am going to install Windows Security Compliance TooPolicyAnalyzer using this <a href="">link</a>
<img width="504" height="122" alt="Screenshot 2025-09-30 at 11 32 34 PM" src="https://github.com/user-attachments/assets/70111aaf-4c0e-430b-ba32-368d9e52c302" />

✅ Install PolicyAnalyzer

✅ Run your PowerShell evidence script to gather:

systeminfo

gpresult.html

secpol.inf

<img width="1096" height="111" alt="Screenshot 2025-09-30 at 11 18 34 PM" src="https://github.com/user-attachments/assets/b9ca8777-de8c-4860-baf6-97b1de520a77" />
