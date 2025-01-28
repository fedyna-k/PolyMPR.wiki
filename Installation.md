# Installation Guide 🛠️

Welcome to the PolyMPR installation guide! This page will walk you through the
steps to set up PolyMPR on your local machine or cloud environment. Whether
you're a developer, system administrator, or HR professional, this guide will
help you get started with PolyMPR quickly and efficiently. 🚀

## Prerequisites 📋

Before you begin, ensure you have the following installed on your system:

1. **Deno**: PolyMPR is built on Deno, so you'll need to install it. If you
   haven't already, follow the
   [Deno installation guide](https://deno.land/#installation).
2. **Docker**: Docker is optional but recommended for containerized deployments.
   Install Docker by following the
   [official Docker installation guide](https://docs.docker.com/get-docker/).
3. **Git**: You'll need Git to clone the PolyMPR repository. Install Git by
   following the
   [official Git installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

## Step 1: Clone the PolyMPR Repository 📥

To get started, clone the PolyMPR GitHub repository to your local machine:

```bash
git clone https://github.com/fedyna-k/PolyMPR.git
```

Once the repository is cloned, navigate to the project directory:

```bash
cd PolyMPR
```

## Step 2: Run PolyMPR Locally 🖥️

To run PolyMPR locally, use Deno or Docker to start the application:

1. Navigate to the project directory (if you're not already there):
   ```bash
   cd PolyMPR
   ```

2. Run the application using Deno or Docker:
   ```bash
   deno task start            # For deno runtime
   docker-compose up --build  # For deno in docker runtime
   ```

This command will start the PolyMPR application, and you should see output
indicating that the server is running.

_Docker will ensure you run on the same context as production._

## Step 3: Access PolyMPR 🌐

Once the application is running, open your web browser and navigate to:

```
https://localhost
```

You should see the PolyMPR homepage, indicating that the installation was
successful. 🎉

## Troubleshooting 🛠️

If you encounter any issues during installation, here are some common
troubleshooting steps:

1. **Deno Permissions**: Deno requires explicit permissions to access files,
   networks, and environments. If you encounter permission errors, try running
   the application with the necessary flags:
   ```bash
   deno run -A main.ts
   ```

2. **Docker Issues**: If Docker fails to build or run the application, ensure
   Docker is running and that you have sufficient resources allocated (e.g.,
   memory and CPU).

3. **Git Errors**: If you encounter issues cloning the repository, ensure you
   have Git installed and that your internet connection is stable.

## Next Steps 🚀

Now that you've successfully installed PolyMPR, you're ready to start exploring
its features! Check out the following resources to continue your journey:

- **[Modules](./modules)**: Learn how to create modules in PolyMPR. 🧩
- **[Tutorials](./tutorials)**: Step-by-step guides to help you get the most out
  of PolyMPR. 🎓
- **[CLI Documentation](./cli)**: Dive into the technical details of PolyMPR's
  CLI. 📄
- **[FAQs](./faqs)**: Find answers to common questions about PolyMPR. ❓
- **[Release Notes](./releases)**: Stay up-to-date with the latest features and
  improvements. 📰

Thank you for installing PolyMPR! If you have any questions or need further
assistance, feel free to reach out to the community or consult the
[FAQs](./faqs). Happy coding! 💻✨
