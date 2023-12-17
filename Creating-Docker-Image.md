# Creating Docker Image with model built in
(1) Get your model.tar.gz file from aws bucket
(2) unpack the model.tar.gz file
After you unpack you will some a model folder and inside some checkpoint files. You can delete these to reduce docker image size.
The important files are config.json, pytorch_model.bin, and traning_args.bin. 
Navigate to the folder 
(3) create an image folder somewhere to organize the files that will be used to create it.
inside the image folder insert the config.json, pytorch_model.bin, and training_args.bin files.
(4) There are some files that are missing which we need to place in there too
For Roberta-base model you want to go to https://huggingface.co/roberta-base/tree/main 
and grab merges.txt, and vocab.json files and put them with the confi.json, etc...
At this point you have all the files you need for the model.
(5) Creating Docker file
Go back to the images file and create a Docker file with no extension on it
(6) Create inference.py file
(7) So at this point you need to have in your root image folder 3 things which is the 
model folder, the Docker file, and the inference.py file
(8) the Docker file, and the inference.py file are in the private repository so check there

(9) Once you have all this ready you want to open command prompt and go to the directory where the 3 things are and do

```
docker build -t name_of_your_docker_image .
```

This will create the docker image and it will take a while.

(10) Running the docker file
After you finishes creating you want to test it before you upload to aws ecs registry

run it by doing

```
docker run -p 8080:8080 name_of_your_docker_image
```

(11) AFter running
After we run the container we want to open up another command prompt and communicate with it to see if it works

(12) Send the texts in the following format

```
curl -X POST http://localhost:8080/invocations -H "Content-Type: application/json" -d "{\"inputs\": [\"Hi tom said that he will remodel my house\"]}"
```

(13) response
the model should respond with 0 or 1
