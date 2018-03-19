Documenting setup steps for our Sensus notification system.

Running EC2 instance, free micro tier:

![](https://user-images.githubusercontent.com/9642167/37619813-edbcb3ce-2b90-11e8-84dd-6c82327308d8.png)

MYSQL DB, with following schema:

![](https://user-images.githubusercontent.com/9642167/37619808-ea150a32-2b90-11e8-9690-e9de56e826fe.png)

Amazon S3 bucket for on-deck notifications:
![](https://user-images.githubusercontent.com/9642167/37620153-cd28f770-2b91-11e8-882b-4bd948bbf61c.png)

Kron job to poll Amazon S3 for new on-deck notifications (code for future use):

- use wget to poll S3:
`[ec2-user ~]$ wget https://my_bucket.s3.amazonaws.com/path-to-file`