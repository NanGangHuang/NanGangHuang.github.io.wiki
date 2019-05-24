## sql 
```
#查询年级中每个班级分数最高的学生
select * from Student where ID in (select max(a.ID) from Student a where score = (select MAX(score) from Student b where a.class_id = b.class_id) group by class_id) 
```