# Serverless Image Resizer and Optimizer

A serverless image processing system built using AWS that automatically
resizes and optimizes images uploaded to Amazon S3.

## Overview

The system allows users to upload an image through a web interface.
The image is securely uploaded to Amazon S3 using a presigned URL.

When the image is uploaded, an S3 event automatically triggers an AWS
Lambda function.

The Lambda function uses Python and Pillow to generate multiple optimized
versions of the image.

## Architecture

User
↓
Frontend
↓
API Gateway REST API
↓
Generate Upload URL Lambda
↓
Amazon S3
↓
S3 Event
↓
Image Resizer Lambda
↓
Pillow
↓
Thumbnail / Medium / Large
↓
Amazon S3
↓
Presigned URLs
↓
Frontend

## AWS Services

- Amazon S3
- AWS Lambda
- Amazon API Gateway
- AWS IAM
- Amazon CloudWatch

## Technologies

- Python
- Pillow
- HTML
- CSS
- JavaScript

## Features

- Automatic image resizing
- Multiple image sizes
- Image optimization
- File size reduction analysis
- Processing time measurement
- Image validation
- Secure presigned uploads
- Secure presigned image access
- Serverless architecture
- CloudWatch logging

## Image Sizes

| Version | Maximum Dimensions |
|---------|--------------------|
| Thumbnail | 150 × 150 |
| Medium | 800 × 800 |
| Large | 1600 × 1600 |

## Workflow

1. User selects an image.
2. Frontend requests a presigned upload URL.
3. API Gateway invokes Lambda.
4. Lambda generates the presigned URL.
5. Browser uploads the image directly to S3.
6. S3 generates an upload event.
7. Image Resizer Lambda is triggered.
8. Pillow processes the image.
9. Thumbnail, medium and large versions are generated.
10. Processed images are stored in S3.
11. Presigned URLs are generated for secure access.
12. Frontend displays the processed images.

## Why Serverless?

The project uses AWS Lambda instead of a continuously running server.
This reduces infrastructure management and allows image processing to
run automatically when an image is uploaded.

## Real-World Applications

- E-commerce platforms
- Social media applications
- Blogging platforms
- News websites
- Learning management systems
- Mobile applications

## Security

The S3 bucket remains private.

Presigned URLs are used for secure image upload and temporary access
to processed images.

AWS IAM policies are used to control access to S3 resources.

## Future Enhancements

- WebP/AVIF optimization
- Image quality selection
- Processing status tracking
- Batch image processing
- Image metadata extraction
- Dashboard for processing statistics
- Automatic deletion of old files
- Custom resize dimensions
- Authentication and user accounts

## Author

Mairaj Shaikh
