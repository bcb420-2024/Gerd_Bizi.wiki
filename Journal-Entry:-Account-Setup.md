**Objective**: Learn how to run a Docker image and make a simple `Hello World` file.

_Estimated time:_ 1 hour

_Time taken:_ 1 hour

I followed the instructions Prof. Isserlin laid out on Quercus. To summarize:

1. I created a `BCB420H1` folder, and within it, made another folder called `account_setup`.
2. I ran the command `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64`

> - I ran into some problems here, for some reason, I couldn't connect to the port, so I selected `4040` instead, and ran the command:
```
docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 4040:4040 risserlin/bcb420-base-image:winter2024-arm64
```
> - However, this wouldn't let me connect to the port, and I realized after that the default port in the image was 8787, so the correct command was:
```
docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p (insert port here):8787 risserlin/bcb420-base-image:winter2024-arm64
```
3. After overcoming this hiccup, I logged into the RStudio instance using:
```
user: rstudio
pass: changeit
```
4. I made a small `hello_world.r` file, saved it to the `projects` directory in the RStudio instance, and it also saved to my `account_setup` directory on my machine.
5. I exited the Docker container.