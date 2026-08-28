# 🖼️ Serverless Image Resizer

A serverless image processing system built using **Amazon S3, AWS Lambda, Python, Boto3, IAM, and Amazon CloudWatch**.

The system automatically processes images whenever they are uploaded to an Amazon S3 bucket. AWS Lambda is triggered by the upload event, resizes the image, and stores the processed version in a separate location.

This project demonstrates how **event-driven serverless architecture** can be used to automate image processing without maintaining a traditional backend server.

---

## 🚀 Project Overview

Image processing is a common requirement in modern web applications, e-commerce platforms, social media applications, content management systems, and digital asset management systems.

Traditionally, image resizing may require a continuously running application server or manual processing.

This project provides a serverless approach where image processing is automatically triggered when a new image is uploaded.

```text
User Uploads Image
        |
        v
   Amazon S3
        |
        | Object Created Event
        v
   AWS Lambda
        |
        | Python + Pillow
        v
 Image Processing
        |
        v
 Resized Image
        |
        v
Amazon S3 Output Location
```

The architecture is event-driven, meaning the image processing function runs only when an image-processing event occurs.

---

# 🎯 Objectives

The main objectives of this project are:

* Automate image resizing using AWS services
* Eliminate manual image-processing steps
* Build a serverless image-processing workflow
* Process images automatically after upload
* Generate optimized image versions
* Store processed images separately from original files
* Learn event-driven AWS architecture
* Implement image processing using Python
* Monitor Lambda execution using CloudWatch

---

# ❗ Problem Statement

Modern applications frequently receive images in different resolutions and file sizes.

For example, a single original image may be too large for:

* Website thumbnails
* Mobile applications
* Product listings
* Profile pictures
* Gallery previews
* Social media content

Manually creating different image sizes can be time-consuming and inefficient.

Running a dedicated image-processing server also introduces additional infrastructure and maintenance requirements.

---

# 💡 Proposed Solution

The proposed solution uses AWS serverless services to automatically resize uploaded images.

When an image is uploaded to Amazon S3:

1. S3 generates an object-created event.
2. The event triggers an AWS Lambda function.
3. Lambda downloads the image temporarily.
4. Python processes the image.
5. The image is resized according to predefined dimensions.
6. The processed image is uploaded to the output location.
7. CloudWatch records the Lambda execution logs.

This creates an automated image-processing pipeline.

---

# ☁️ AWS Architecture

```text
                         User
                           |
                           |
                    Upload Image
                           |
                           v
                  +----------------+
                  |   Amazon S3    |
                  | Input Bucket   |
                  +----------------+
                           |
                    Object Created
                           |
                           v
                  +----------------+
                  |  AWS Lambda    |
                  | Python/Boto3   |
                  +----------------+
                           |
                    Image Processing
                           |
                           v
                  +----------------+
                  | Pillow Library |
                  | Resize Image   |
                  +----------------+
                           |
                           v
                  +----------------+
                  |   Amazon S3    |
                  | Output Folder  |
                  +----------------+
                           |
                           v
                    Resized Image

                           |
                           v
                  +----------------+
                  | Amazon         |
                  | CloudWatch     |
                  +----------------+
```

---

# 🧩 AWS Services Used

| AWS Service           | Purpose                                   |
| --------------------- | ----------------------------------------- |
| **Amazon S3**         | Stores original and processed images      |
| **AWS Lambda**        | Executes the image-processing logic       |
| **AWS IAM**           | Provides controlled permissions to Lambda |
| **Amazon CloudWatch** | Monitors Lambda execution and stores logs |

---

# ⚙️ How the System Works

## Step 1: Image Upload

The user uploads an image to the configured Amazon S3 input location.

Example:

```text
input/
└── photo.jpg
```

---

## Step 2: S3 Event Trigger

Amazon S3 detects that a new object has been created.

The S3 event invokes the configured AWS Lambda function.

```text
S3 Object Created
        |
        v
Lambda Trigger
```

---

## Step 3: Lambda Processing

AWS Lambda receives information about the uploaded object.

The function identifies:

* Bucket name
* Object key
* Image filename
* Image location

The image is then downloaded into Lambda's temporary storage for processing.

---

## Step 4: Image Resizing

Python is used to process the image.

The project uses the **Pillow** image-processing library.

The image can be resized according to predefined dimensions.

For example:

```text
Original Image
     |
     +----> Thumbnail
     |
     +----> Medium
     |
     +----> Large
```

---

## Step 5: Store Processed Image

After processing, the resized image is uploaded back to Amazon S3.

A separate output location can be used to prevent the Lambda function from repeatedly processing its own output.

Example:

```text
S3 Bucket
│
├── input/
│   └── photo.jpg
│
└── output/
    └── photo_resized.jpg
```

---

# 🖼️ Multiple Image Sizes

The system can be configured to generate multiple versions of an uploaded image.

Example:

| Version   | Example Size | Purpose                |
| --------- | -----------: | ---------------------- |
| Thumbnail |    150 × 150 | Small previews         |
| Medium    |    800 × 800 | Web display            |
| Large     |  1200 × 1200 | Higher-quality display |

The exact dimensions can be changed according to application requirements.

---

# 🔄 Processing Workflow

```text
          Image Upload
               |
               v
        Amazon S3 Input
               |
               v
       S3 Event Trigger
               |
               v
         AWS Lambda
               |
               v
       Download Image
               |
               v
        Pillow Processing
               |
               v
         Resize Image
               |
               v
       Upload Processed
            Image
               |
               v
       Amazon S3 Output
               |
               v
       CloudWatch Logs
```

---

# 🐍 Python Processing

The Lambda function uses Python and Boto3 to interact with AWS services.

The general processing flow is:

```text
Receive S3 Event
       |
       v
Read Bucket + Object Key
       |
       v
Download Image
       |
       v
Open Image with Pillow
       |
       v
Resize Image
       |
       v
Save Processed Image
       |
       v
Upload to S3
```

The Lambda function is designed to process images automatically without requiring a continuously running server.

---

# 🔐 IAM Permissions

AWS IAM is used to control what the Lambda function can access.

The Lambda execution role requires appropriate permissions for:

### Amazon S3

* Read uploaded objects
* Write processed objects

### Amazon CloudWatch Logs

* Create log groups
* Create log streams
* Write log events

Permissions should follow the **principle of least privilege**, allowing only the required actions on the required resources.

---

# 📊 Monitoring with CloudWatch

Amazon CloudWatch is used to monitor Lambda execution.

CloudWatch Logs can help identify:

* Function execution
* Uploaded file information
* Image-processing results
* Processing errors
* S3 access problems
* Lambda runtime errors

Example logging flow:

```text
Image Uploaded
      |
      v
Lambda Invoked
      |
      v
Image Processing
      |
      v
Resize Successful
      |
      v
Upload Successful
```

CloudWatch provides useful information for troubleshooting and monitoring the system.

---

# 🛡️ Error Handling

The image-processing workflow should handle common problems such as:

* Invalid image files
* Missing S3 objects
* Unsupported image formats
* S3 permission errors
* Image-processing failures
* Lambda execution errors

Proper exception handling prevents individual processing failures from causing unexpected application behavior.

---

# 📁 Project Structure

A recommended project structure is:

```text
serverless-image-resizer/
│
├── lambda_function.py
├── requirements.txt
├── iam-policy.json
├── trust-policy.json
├── README.md
├── .gitignore
│
└── screenshots/
    ├── s3-input.png
    ├── s3-output.png
    ├── lambda.png
    ├── cloudwatch.png
    └── architecture.png
```

The actual file structure may vary depending on the final implementation.

---

# 🧪 Testing

The project can be tested by uploading an image to the configured S3 input location.

### Test Flow

```text
Upload Image
     |
     v
Check S3 Input
     |
     v
Lambda Triggered
     |
     v
Image Processed
     |
     v
Check S3 Output
     |
     v
Verify Resized Image
```

### Expected Result

After uploading an image, a processed/resized version should appear in the configured output location.

---

# 📸 Project Screenshots

Screenshots can be added to demonstrate the actual implementation.

## S3 Input

```markdown
![S3 Input](screenshots/s3-input.png)
```

## Uploaded Image

```markdown
![Uploaded Image](screenshots/uploaded-image.png)
```

## Lambda Function

```markdown
![AWS Lambda](screenshots/lambda.png)
```

## Lambda Execution

```markdown
![Lambda Execution](screenshots/lambda-execution.png)
```

## Resized Output

```markdown
![Resized Output](screenshots/s3-output.png)
```

## CloudWatch Logs

```markdown
![CloudWatch](screenshots/cloudwatch.png)
```

## Architecture

```markdown
![Architecture](screenshots/architecture.png)
```

> Before uploading screenshots, make sure they do not contain AWS access keys, secret keys, passwords, account credentials, private information, or other sensitive data.

---

# 💻 Technology Stack

## Programming Language

* Python

## AWS Services

* Amazon S3
* AWS Lambda
* AWS IAM
* Amazon CloudWatch

## Python Libraries

* Boto3
* Pillow

## Development Tools

* AWS Management Console
* AWS CLI
* PowerShell
* Git
* GitHub

---

# 🌟 Key Features

* ⚡ Serverless image processing
* 📤 Automatic processing after S3 upload
* 🖼️ Automatic image resizing
* 📁 Separate original and processed image locations
* 🐍 Python-based processing
* ☁️ Event-driven AWS architecture
* 🔐 IAM-based permissions
* 📊 CloudWatch monitoring
* 📈 Scalable serverless design
* 🔧 Configurable image dimensions

---

# 💼 Real-World Applications

The architecture used in this project can be adapted for several real-world applications.

### 🛒 E-Commerce

Automatically create product image thumbnails and optimized versions.

### 👤 Profile Images

Generate standard-sized profile pictures after users upload images.

### 📰 Content Management Systems

Automatically create optimized images for articles and blogs.

### 📱 Mobile Applications

Generate smaller images suitable for mobile devices.

### 🖼️ Digital Asset Management

Automatically create multiple image versions for different use cases.

### 🌐 Web Applications

Reduce image dimensions and improve the efficiency of image delivery.

---

# 📈 Advantages

### No Dedicated Server

AWS Lambda eliminates the need for a continuously running image-processing server.

### Event-Driven

Processing occurs automatically when an image is uploaded.

### Scalable

The serverless architecture can handle varying workloads without manually managing servers.

### Automated

No manual image resizing is required after uploading an image.

### Cost Efficient

With serverless execution, compute resources are used when processing is required rather than maintaining an always-running server.

### Cloud-Based

Images and processing workflows are managed using AWS cloud services.

---

# ⚠️ Limitations

The current implementation has some limitations:

* Lambda execution time and resource limits apply
* Very large images may require additional optimization
* Extremely high-resolution images can require significant memory
* Processing large files may require a different architecture
* Supported image formats depend on the image-processing implementation

For very large-scale image processing, services such as AWS Step Functions, Amazon SQS, or specialized image-processing architectures could be introduced.

---

# 🔮 Future Enhancements

The project can be extended with several advanced features.

## Multiple Resolutions

Automatically generate:

```text
Thumbnail
Medium
Large
Original
```

---

## Image Optimization

Compress images while maintaining acceptable visual quality.

---

## WebP Conversion

Automatically convert uploaded images into WebP format for more efficient web delivery.

---

## Automatic Metadata Extraction

Extract useful image information such as:

* Width
* Height
* Format
* File size
* Metadata

---

## Content-Based Processing

Different image-processing rules could be applied depending on the uploaded image type or use case.

---

## Processing Dashboard

A web dashboard could display:

* Number of images processed
* Successful processing count
* Failed processing count
* Processing timestamps
* Image sizes
* Storage information

---

## Notifications

Amazon SNS could be added to notify administrators when processing succeeds or fails.

---

## Large File Processing

For large-scale workloads, the system could be extended using additional AWS services such as:

* Amazon SQS
* AWS Step Functions
* Amazon EventBridge

This would provide more advanced workload management and reliability.

---

# 🔬 Research Potential

This project can also serve as a foundation for research into **serverless image-processing systems**.

Possible research areas include:

* Serverless image-processing performance
* Processing latency
* Cost comparison between serverless and traditional servers
* Automatic image optimization
* Multi-resolution image generation
* Event-driven cloud architectures
* Serverless scalability
* Cloud-based media processing

Potential evaluation metrics include:

```text
Processing Time
Lambda Duration
Memory Usage
Image Size Reduction
Number of Images Processed
Execution Cost
Success Rate
```

These metrics can be used to evaluate the efficiency of the proposed architecture.

---

# 🔒 Security

Never store AWS credentials directly inside the source code.

Do not upload:

```text
AWS Access Keys
AWS Secret Keys
Passwords
Private Keys
.env files
AWS credential files
```

Use AWS IAM roles and policies to provide controlled access to AWS resources.

The S3 bucket should also be configured according to the application's security requirements, avoiding unnecessary public access.

---

# 🎓 Learning Outcomes

Through this project, practical experience was gained in:

* AWS Lambda
* Amazon S3
* Event-driven architecture
* Python image processing
* Boto3
* IAM permissions
* CloudWatch monitoring
* Serverless application design
* S3 event notifications
* Cloud-based file processing
* AWS CLI
* Git and GitHub

---

# 🏁 Conclusion

The **Serverless Image Resizer** demonstrates how AWS serverless services can be combined to create an automated and scalable image-processing workflow.

By using **Amazon S3, AWS Lambda, Python, Boto3, IAM, and CloudWatch**, the system automatically processes images after upload without requiring a continuously running application server.

The architecture provides a strong foundation for real-world applications such as e-commerce platforms, content management systems, social applications, profile-image processing, and digital asset management.

The project can be further extended with image optimization, WebP conversion, multiple resolutions, notifications, analytics, and large-scale processing capabilities.

---

# 👨‍💻 Author

**Mairaj Shaikh**

MCA Student | AWS & Python Developer

---

## 📄 Disclaimer

This project was developed for educational, learning, and research purposes. Production deployments should include appropriate security controls, error handling, monitoring, access restrictions, and cost management.
