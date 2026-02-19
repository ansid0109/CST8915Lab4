# CST8915 Lab 4: Introduction to Docker

**Student Name**: Anoop Sidhu
**Student ID**: 040984994
**Course**: CST8915 Full-stack Cloud-native Development
**Semester**: Winter 2026

---
## Demo Video

🎥 [Watch Demo Video](https://youtu.be/D5xqfGeQcYM)

---

## Reflection Questions

1. What are the main differences between a Docker image and a Docker container?
   A docker image is a static, read-only template, akin to a blueprint for creating docker containers.
   A container, on the other hand is created from an image, like a lightweight virtual machine, which is running a particular operating system sharing the same kernel as your host OS.

2. Explain how Docker's layered architecture improves efficiency.
   Using layers ensures reusability of certain 'steps' within the image creation process. They are shared between images, for example - `python-alpine-3.14` and `nodejs-alpine-3.14` will probably be using sharing layers since alpine linux is common to both.
   
3. Why does each container get its own writable layer?
   Each container has its own file operations, so it would be impractical and chaotic to manage a common writable layer across containers.
   For example, if you add a particular file on a container (in a location that isn't using bind mounts), another container cannot read or modify it, ensuring the file has access and is secure within its own container.

4. What are the benefits of using Docker Compose over running containers individually?
   Docker Compose grants us a way to centrally manage containers and also lets them communicate within the same network. It also handles dependencies, so if two separate containers use, for example, a database, it ensures that it is running for them when we start them up.
