# IT 123 – Week 3 Lab: Linux User and Group Management

## 1. Guided Activity: Creating Users, Groups, and Permissions

### Step 1: User and Group Setup
Created the user `student2`, added a description note, created the `labusers` group, and added `student2` into it.

```bash
sudo adduser student2
sudo usermod -c "Test account for Week 3 Lab" student2
sudo groupadd labusers
sudo usermod -aG labusers student2
Step 2: Shared Folder Setup
Created the /labdata folder, set the owner and group to root:labusers, and applied 770 permissions so only root and group members have access.

sudo mkdir /labdata
sudo chown root:labusers /labdata
sudo chmod 770 /labdata
Step 3: Permission Testing
Full Access Test: Logged in as student2 and created testfile.txt inside /labdata.

Restricted Access Test: Changed permissions to 750 using sudo chmod 750 /labdata. Tried to create denied.txt as student2, which was blocked with a permission error.

Screenshot: labdata_allowed.jpg
Screenshot: labdata_denied.jpg

2. Lab Exercise: Setting Up Faculty and Student Access
Step 1: Create Accounts and Groups
Created accounts for faculty and students, created their respective groups, assigned each user to the right group, and verified account details.

sudo adduser faculty2
sudo adduser student4
sudo groupadd facultygrp
sudo groupadd studentgrp
sudo usermod -aG facultygrp faculty2
sudo usermod -aG studentgrp student4
id faculty2
id student4

Screenshot: groups_check.jpg

Step 2: Create Folders and Set Permissions

/facultydata: Owned by root:facultygrp, set to 770 (read and write for faculty group).

/studentdata: Owned by root:studentgrp, set to 750 (read-only for student group), and added sample_read.txt.

sudo mkdir /facultydata
sudo mkdir /studentdata
sudo chown root:facultygrp /facultydata
sudo chmod 770 /facultydata
sudo chown root:studentgrp /studentdata
sudo chmod 750 /studentdata
sudo touch /studentdata/sample_read.txt
ls -ld /facultydata /studentdata

Screenshot: permissions_check.jpg

3. Testing and Results

Faculty Account Test (faculty2)
Creating a file in /facultydata: Success (Allowed)

Opening /studentdata: Failed (Permission denied)

Screenshot: faculty_test.jpg

Student Account Test (student4)
Reading files in /studentdata: Success (Allowed)

Creating a file in /studentdata: Failed (Permission denied)

Opening /facultydata: Failed (Permission denied)

Screenshot: student_test.jpg