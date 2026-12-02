# Project submission: Docker image, demo, and mentor verification

## 1. The project is submitted as a Docker image on Dec 12

Build your project as a Docker image and push it to Docker Hub.

- Name the repository `dsai456-2627-<team-name>` and tag the image `final`.
- Keep the repository **private** and add the three of us as collaborators with read access. The docker usernames will be announced later. In Docker Hub: open the repository, go to Settings, then Collaborators, then add each username.
- The image must contain everything needed to reproduce your result: code, the trained model weights, and a README. It should also have the project code.
- Running the image must load system and run it. No training at demo time. It should load the saved models and evaluate the models on the test data and show these numbers and show training curves and error analysis.
- Give one default command that does this, for example:

  ```bash
  docker run --rm <your-dockerhub-user>/dsai456-2627-<team-name>:final
  ```

- The image must run on CPU only, on a laptop with no GPU.
- Keep the evaluation run under 5 minutes.
- Pin your library versions and fix the random seed so the printed numbers come out the same on our machine as on yours.

Pull and run your own image on a clean machine before you submit. If we cannot pull it and cannot run it, the project is not submitted and grades will be deducted.

## 2. What goes on Moodle by Saturday, December 18

A PDF file that has the following: 

- The Docker Hub repository link.
- The exact `docker pull` and `docker run` commands.
- The final report.
- Your slides.
- The mentor comment.


## 3. Presentation: 15 minutes plus 5 minutes of questions

- Demos run in weeks 14 and 15. Slots will be posted on Moodle.
  
- Every member of the team speaks.

Deadlines are firm.
