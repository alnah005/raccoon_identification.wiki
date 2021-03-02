The Megadetector in our previous work only classifies three classes (animal, human, vehicle). So, we need to fine tune the model to classify the classes we care about (raccoon, skunk, human, fox, other, cat). Then, use the fine tuned model to detect all the raccoons in our dataset.

For this, megadetector, tensorflow 1, singularity, and slurm debugging were necessary. However, the main new things that needed to be created (from scratch or templates were the following (all found in raccoon_identification/Mega_detector_raccoon_transfer_learning):

1. images in `images_eval` and `images_train` had to be converted to tensorflow records found in `data` using `images_to_records.py` and labels found in `raccoon_volunteer_labels.json` 

2. To run the appropriate tensorflow libraries that were pointed out in the tensorflow 1 object detection documentation and the megadetector documentation, docker was used to create a [container](https://hub.docker.com/repository/docker/suhailibrahim/tfod). This container was then converted to a singularity file so that we can run it on MSI. MSI does not have docker enabled since docker requires root privileges.

3. To run a job on MSI, we need to execute slurm commands that are found in `job.sh`. 

> Implicitly, `job.sh` calls `commands.sh` which contains the commands that run the tensorflow training.

4. In the tensorflow 1 documentation, developers must call and/or modify mainly `model_main.py` which is responsible for deploying everything.

5. `model_main.py` requires a configuration file `md_v4.1.0.config` which was downloaded from microsoft megadetector documentation. The config file was edited as appropriate for the purposes of this project (such as classes, new paths,...etc)

6. Results of the training are found in `log_files`.

7. The log files were then parsed and shown [here](https://github.com/alnah005/raccoon_identification/tree/main/Results/expirement3)