*  Signup for GCP and create a project [Start Here](https://cloud.google.com/). As of January 16, 2018, users are provided a $300 credit from Google that lasts for 12 months to run GCP instances
    *  Google Project Creation: https://cloud.google.com/resource-manager/docs/creating-managing-projects
    *  [GCP instructions](https://cloud.google.com/compute/docs/images/import-existing-image) **Start from 'Import the image to your custom images list'**  
    *  [Fantastic video showing exactly howto build GCP instance starting from the raw disk image](https://youtu.be/YlcR6ZLebTM?t=827)  
*  Install [Google Cloud SDK](https://cloud.google.com/sdk/) on host used to control GCP (laptop/desktop with Windows, MacOS or Linux that supports the GCP SDK)  
*  Download the CCF-VM Cloud image [CCF-VM_3.0.tar.gz](https://drive.google.com/file/d/1v9j0W0zXC3eEXws_pVaXzWgcI_8swT3W)
*  Run the following commands to install and log into CCF-VM Cloud  
    ```bash
    gsutil mb gs://<GCP Storage Bucket Name>/
    gsutil cp CCF-VM_3.0.tar.gz gs://<GCP Storage Bucket Name>/CCF-VM_3.0.tar.gz
    gcloud compute images create ccf-vm-image --source-uri gs://<GCP Storage Bucket Name>/CCF-VM_3.0.tar.gz
    gcloud compute instances create ccf-vm --image ccf-vm-image --machine-type n1-standard-4 --zone <GCP zone>
    gcloud compute ssh ccf-vm --zone <GCP zone>
    ```  

**HIGHLY RECOMMEND PLACING CCF-VM BEHIND A STRONG FIREWALL OR BASTION HOST**