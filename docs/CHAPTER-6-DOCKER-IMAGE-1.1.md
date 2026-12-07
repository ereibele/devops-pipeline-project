# Chapter 6 - Docker Image 1.1 Documentation

## Historical Build Record

During Chapter 6, the Flask application was containerized and built as:

    trinitech-devops-app:1.1

The image was subsequently verified on the Jenkins/Docker server.

## Important Version Distinction

The Docker image tag was 1.1. The Flask application version displayed inside that image was 1.0.

- Docker image tag: 1.1
- Flask application version: 1.0
- Application heading: Trinitech DevOps CI/CD Pipeline1

## Historical Image Identification

The original Chapter 6 image was identified on jenkins01 using image ID:

    213aad83755e

The image was also available under the tag:

    trinitech-devops-app:790b79d

The historical tag 1.1 was restored by assigning it to that same image ID. This preserved the original image without rebuilding it or disturbing the Chapter 7 version 1.2 image.

## Relationship to Chapter 7

Chapter 7 introduced application version 1.2 and the corresponding Docker image:

    trinitech-devops-app:1.2

Both images are retained for the cumulative Chapter 8 and Chapter 9 deployment workflow.

## Documentation Note

This file records the historical Chapter 6 build and its verification. It does not claim that the Flask application version inside the 1.1-tagged image was 1.1.
