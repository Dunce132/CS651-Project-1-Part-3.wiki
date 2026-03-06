Welcome to CS651 Spring 2026 Group 2's Wiki page! Below are the images and steps on how we created our S3 Bucket to store our Docker Image.

First step is to go to the S3 page on AWS and create the bucket with these settings and name.
<img width="2310" height="1050" alt="image" src="https://github.com/user-attachments/assets/453da201-f712-443a-baee-324279f9be39" />

After creating the bucket, this is our static page's URL
<img width="1093" height="391" alt="image" src="https://github.com/user-attachments/assets/97931b17-794b-49b8-a761-b42ab987e328" />

Additionally, we made sure the public can access our static page by disabling all these settings
<img width="994" height="365" alt="image" src="https://github.com/user-attachments/assets/1aed44e2-32d3-4ac1-b9d5-a8e961c5ed45" />

To ensure the contents of our static page is readable, we created our ARN policy like this
<img width="989" height="374" alt="image" src="https://github.com/user-attachments/assets/eb1f7d5e-e3fe-49ac-9091-8d8ed89756c6" />

Then, we uploaded the contents of our static page into the S3 bucket along with which folder each file belongs in
<img width="993" height="371" alt="image" src="https://github.com/user-attachments/assets/2911c12a-782c-4d2e-b35c-27d1ad72371f" />
<img width="1014" height="378" alt="image" src="https://github.com/user-attachments/assets/172792a4-b5a6-4535-982c-6fada769f638" />

Finally once the page is deployed, this is the final result including the page's URL at the top
<img width="1899" height="996" alt="image" src="https://github.com/user-attachments/assets/8b4f2ea3-093f-4d56-9f67-21f3f3495250" />

