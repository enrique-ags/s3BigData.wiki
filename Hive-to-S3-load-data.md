Welcome to the s3BigData wiki!
My csv is located at: 
https://raw.github.com/vincentarelbundock/Rdatasets/master/csv/datasets/discoveries.csv

-- in linux we run 
wget https://raw.github.com/vincentarelbundock/Rdatasets/master/csv/datasets/discoveries.csv

--Create local table in hive for Stage:
create table discovery(
id int, 
time int,
discoveries int
)
ROW FORMAT DELIMITED 
FIELDS TERMINATED BY ','
--Load data in local table
Load data local inpath 'discoveries.csv' into table discovery ;

--Create external table in S3
create external table discoveryS3(
id int, 
time int,
discoveries int
)PARTITIONED BY (Years int)
ROW format DELIMITED 
LOCATION 's3://aws-logs-926286984871-us-west-2/discovery';


--Load data from Local to External Table:
insert overwrite table discoveryS3 partition (Years=1958) select a.id,a.time, a.discoveries  from discovery a where a.time = 1958 ;

--In AWS you can make this partition public so you can download the files, the path below will download the file generated above

https://s3.console.aws.amazon.com/s3/object/aws-logs-926286984871-us-west-2/discovery/years=1958/000000_0?region=us-west-2&tab=overview
