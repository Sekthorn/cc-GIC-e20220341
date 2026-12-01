# Lab 3: AWS Storage Options (S3, EBS, EFS)

**Name:** Sek Thorn
**Student ID:** e20220341
**Course:** ITC-I5GIC-CC
**Region:** us-east-1 (N. Virginia)

---

## 1. Objectives

In this lab I worked with the three main AWS storage services:

1. **S3:** created a bucket, uploaded objects and hosted a static website with a bucket policy.
2. **EBS:** created a volume, attached it to an EC2 instance, formatted and mounted it, then moved it to a second instance.
3. **EFS:** created a file system with mount targets and mounted it on two instances in different Availability Zones.
4. Compared the three services and when to use each.

---

## 2. Part 2.1: Amazon S3

### Task 1: Create a bucket and upload files

I created the bucket `static-web-bucket-888211193674` in us-east-1. I turned off *Block all public access* (and acknowledged the warning), because the website needs public reads, which I allow later through a bucket policy. I then uploaded `index.html` and `error.html`.

**Screenshot 01: bucket list**

![S3 bucket list](images/01-s3-bucket-list.png)

**Screenshot 02: objects in the bucket**

![S3 objects](images/02-s3-objects.png)

### Task 2: Static website hosting and bucket policy

In **Properties → Static website hosting** I enabled hosting with `index.html` as the index document and `error.html` as the error document. Opening the endpoint before adding a policy returned **403 Forbidden**, because turning off Block Public Access is not enough on its own: the bucket also needs a policy that allows public reads.

I then added this bucket policy, with the bucket ARN in the `Resource` field:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Principal": "*",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::static-web-bucket-888211193674/*"
    }
  ]
}
```

| Element | Meaning |
|---|---|
| `Sid` | A unique ID for the statement |
| `Principal: "*"` | Anyone may perform the action |
| `Effect: Allow` | The action is permitted |
| `Action: s3:GetObject` | Read objects from the bucket |
| `Resource: <arn>/*` | Applies to every object in the bucket |

After saving the policy, the website endpoint showed the page.

**Screenshot 03: static website**

![S3 website](images/03-s3-website.png)

---

## 3. Part 2.2: Amazon EBS

### Task 3: Launch two EC2 instances

I created the security group `ec2instances-sg` (inbound SSH from Anywhere-IPv4) and launched `instance-1` and `instance-2` with:

- Ubuntu Server 24.04 LTS, t3.medium, no key pair (connected with EC2 Instance Connect)
- Default VPC, subnet in **us-east-1a**
- 8 GiB gp3 root volume

### Task 4: Create an EBS volume

I renamed the two root volumes to `Root Volume 1` and `Root Volume 2` and created a new 8 GiB gp3 volume named `Backup Volume` in **us-east-1a**. An EBS volume can only be attached to instances in the same Availability Zone where it was created, so the volume and both instances had to be in us-east-1a.

### Task 5: Attach and mount the volume

I attached Backup Volume to `instance-1` as `/dev/sdf`. In the instance, `lsblk` showed the root disk as `nvme0n1` (partitioned and mounted at `/`) and the new volume as `nvme1n1` (8 GiB, no partitions, no mount point). On t3 instances EBS volumes appear as NVMe devices, so `/dev/sdf` shows up as `nvme1n1`.

I formatted and mounted it, then wrote a test file:

```bash
sudo mkfs -t ext4 /dev/nvme1n1
sudo mkdir /mnt/my-ebs-volume
sudo mount /dev/nvme1n1 /mnt/my-ebs-volume
sudo su
cd /mnt/my-ebs-volume
echo "This is a test file" > testfile.txt
```

**Screenshot 05: `lsblk` showing the attached volume**

![lsblk](images/05-ebs-lsblk.png)

### Task 6: Move the volume to instance-2

I unmounted the volume on `instance-1` (`sudo umount -l /mnt/my-ebs-volume`), detached it in the console, and attached it to `instance-2`. On `instance-2` I created the mount point and mounted it **without running `mkfs` again**, since formatting would erase the data:

```bash
sudo mkdir /mnt/my-ebs-volume
sudo mount /dev/nvme1n1 /mnt/my-ebs-volume
cd /mnt/my-ebs-volume
cat testfile.txt
```

The output was `This is a test file`, so the data persisted independently of the original instance.

**Screenshot 06: `cat testfile.txt` on instance-2**

![EBS second instance](images/06-ebs-second-instance.png)

---

## 4. Part 2.3: Amazon EFS

### Task 7: Create the EFS file system

I created a security group `efs-sg` (inbound NFS from Anywhere-IPv4) and a file system named `clab-efs` with these settings:

- Type: **Regional**
- Automatic backups: **disabled**
- Lifecycle: Transition into Archive set to **None**
- Encryption: enabled (default)
- Throughput mode: **Enhanced / Elastic**
- Two mount targets, in **us-east-1a** and **us-east-1b**, both using `efs-sg`

**Screenshot 07: EFS file system and mount targets**

![EFS file system](images/07-efs-file-system.png)

### Task 8: Launch a third instance

I launched `instance-3` (Ubuntu 24.04, t3.medium, 7 GiB gp3, `ec2instances-sg`) in the **us-east-1b** subnet, so that it uses the mount target in its own Availability Zone.

### Task 9: Mount EFS

On `instance-1` and `instance-3` I installed the Amazon EFS client (`amazon-efs-utils` 3.4.0) by building it from source (`./build-deb.sh`) and installing the resulting `.deb`, then created the mount point and mounted the file system:

```bash
sudo mkdir -p /home/ubuntu/efsmount
sudo mount -t efs -o tls fs-07f67b527bd0c56c2 /home/ubuntu/efsmount
df -h | grep efsmount
```

`df -h` showed the file system mounted at `/home/ubuntu/efsmount`.

### Task 10: Share a file between instances

On `instance-1` I created a file in the EFS mount:

```bash
cd ~/efsmount
sudo su
echo "Creating a sample file from instance 1" >> file_from_1.txt
```

**Screenshot 08: writing the file on instance-1**

![EFS write](images/08-efs-write.png)

On `instance-3` (a different instance in a different Availability Zone) I listed the mount and read the file:

```bash
cd ~/efsmount
ls
cat file_from_1.txt
```

The output showed `file_from_1.txt` and its contents, `Creating a sample file from instance 1`. This confirms that both instances see the same file system at the same time.

**Screenshot 09: reading the file on instance-3**

![EFS read](images/09-efs-read.png)

---

## 5. Comparison of S3, EBS and EFS

| | **S3** | **EBS** | **EFS** |
|---|---|---|---|
| Storage type | Object storage | Block storage | File storage (NFS) |
| Access | HTTP/HTTPS via URL or API | Attached to one EC2 instance (like a disk) | Mounted by many instances at once |
| Scope | Regional, accessed from anywhere | One Availability Zone | Regional (across AZs) |
| Sizing | Virtually unlimited, up to 5 TB per object | Fixed size you choose | Grows and shrinks automatically |
| Persistence | Independent of any instance | Persists if not a root volume | Independent of any instance |
| Typical use | Static websites, backups, data lakes, media | Boot volumes, databases, OS and app disks | Shared content, home directories, CMS, parallel workloads |
| Cost model | Pay for storage used and requests | Pay for provisioned size | Pay for storage used |

### Choosing one

- **S3:** use it for static websites, backups and archives, logs and large amounts of unstructured data that many users or services read over the network.
- **EBS:** use it when one instance needs a fast, low-latency disk, such as a database or an operating system volume.
- **EFS:** use it when several instances (possibly in different AZs) must read and write the same files at the same time.

---

## 6. Problems and what I learned

- **Public access to S3 needs two steps.** Unchecking *Block all public access* still gave 403 Forbidden until I added the bucket policy.
- **Availability Zone matters for EBS.** A volume can only be attached to instances in its own AZ, so I made sure the volume and both instances were in us-east-1a. I also noticed that one of my first instances was launched in the wrong subnet (us-east-1b) and corrected it before attaching the volume.
- **Instance details must match the lab.** My first launch used the wrong Ubuntu version (26.04 instead of 24.04) and a t3.micro instance type. I relaunched or resized to Ubuntu 24.04 on t3.medium, since the EFS client is built from source and needs more memory than t3.micro provides.
- **NVMe device names.** On t3 instances `/dev/sdf` appears as `/dev/nvme1n1`, so I always checked `lsblk` before formatting or mounting.
- **Never run `mkfs` twice.** I only formatted the volume once, on `instance-1`. On `instance-2` I mounted it directly so that the data was kept.
- **Pasted multi-line commands.** When several commands were pasted at once, some did not run as expected, so I ran them one at a time and checked the result with `lsblk`.
- **Mount paths.** After `cd ..` I was in the wrong folder, so the relative mount path failed. Using the full path `/home/ubuntu/efsmount` avoids this.
- **Mount targets and security groups.** EFS is reached through mount targets in each AZ, and the `efs-sg` security group must allow NFS for the instances to mount the file system.

---

## 7. Clean up

After taking all screenshots, I deleted the resources in this order: terminated the three EC2 instances, deleted the EFS file system `clab-efs`, deleted the Backup Volume, deleted the security groups `efs-sg` and `ec2instances-sg`, then emptied and deleted the S3 bucket.
