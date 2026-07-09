# Goutham Reddy Portfolio Website

A static portfolio website deployed on Amazon S3 using AWS Static Website Hosting.

## Project Overview

This project is a personal portfolio website hosted as a static website using Amazon S3. The website showcases my profile, skills, projects, and contact information.

The project demonstrates deploying a static web application on AWS using S3 Static Website Hosting with public access configuration.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3
- AWS Static Website Hosting

## Project Structure

gouthamreddy-portfolio

├── index.html  
├── style.css  
├── script.js  
├── documentation  
│   └── screenshots  
└── README.md

## AWS Deployment Steps

1. Created an Amazon S3 bucket for hosting the portfolio website.
2. Uploaded website files to the S3 bucket.
3. Enabled S3 Static Website Hosting.
4. Configured public access settings.
5. Added a bucket policy to allow public read access.
6. Tested the website using the S3 website endpoint.

## AWS Architecture

The portfolio website is hosted using Amazon S3 Static Website Hosting.

Architecture flow:

User Browser  
↓  
Amazon S3 Static Website Hosting  
↓  
HTML, CSS, JavaScript files stored in S3 Bucket

AWS Services Used:

- Amazon S3 for static website hosting
- S3 Bucket Policy for public access
- S3 Website Endpoint for hosting URL

## Deployment Screenshots

### 1. S3 Dashboard
![S3 Dashboard](documentation/screenshots/01-s3-dashboard.png)

### 2. Bucket Created
![Bucket Created](documentation/screenshots/02-bucket-created.png)

### 3. Files Uploaded
![Files Uploaded](documentation/screenshots/03-files-uploaded.png)

### 4. Website Settings Edited
![Website Settings](documentation/screenshots/04-website-hosting-settings-edited.png)

### 5. Static Website Enabled
![Static Website Enabled](documentation/screenshots/05-static-website-enabled.png)

### 6. Bucket Policy
![Bucket Policy](documentation/screenshots/06-bucket-policy.png)

### 7. Live Website
![Live Website](documentation/screenshots/07-live-website.png)


## Live Website

The portfolio website is deployed and accessible through the Amazon S3 Static Website endpoint.

Live URL:

http://gouthamreddy-portfolio-2026.s3-website-us-west-2.amazonaws.com


## Future Improvements

- Add a custom domain using Amazon Route 53.
- Enable HTTPS using Amazon CloudFront.
- Improve website performance and optimization.
- Add more projects and features.