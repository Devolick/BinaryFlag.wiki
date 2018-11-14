### Create Table

create table MyBinaryTable(
id int not null identity(1,1),
name varchar(128) NOT NULL,
mybinary varbinary(max) NULL,
PRIMARY KEY (id)
);

### Insert values

insert into MyBinaryTable
(name,mybinary)
values
('dzmitry',null),
('mike',0x0),
('bill',null)

### Update binary

update MyBinaryTable
set mybinary = dbo.SetBinaryFlag(32,1,mybinary)
where name = 'dzmitry'

### Select Flag

select * 
from MyBinaryTable
where dbo.HasBinaryFlag(32,mybinary) = 1

### Create Binary

update MyBinaryTable
set mybinary = dbo.CreateBinaryIndexes('32,44,209,405',',')
where name = 'dzmitry'

### Print Indexes

declare @indexes nvarchar(max) = '';
select @indexes = dbo.FindBinaryIndexes(mybinary,',')
from MyBinaryTable
where name = 'dzmitry'

print @indexes;
