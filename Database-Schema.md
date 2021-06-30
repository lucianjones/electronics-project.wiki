![electricdb](https://user-images.githubusercontent.com/63375283/123992237-715bd700-d999-11eb-884c-6552395704c7.png)


# Users

|Name             |Type          |Details  |
|-----------------|--------------|---------|
|id               |integer       |PK       |
|user_name        |varchar(50)   |         |
|email            |varchar(100)  |         |
|password         |varchar(50)   |         |

# Projects

|Name         |Type         |Details  |
|-------------|-------------|---------|
|id           |integer      |PK       |
|user_id      |integer      |FK       |
|name         |varchar(50)  |         |


# Saved (Join table)

|Name       |Type     |Details  |
|-----------|---------|---------|
|id         |integer  |PK       |
|user_id    |integer  |FK       |
|project_id |integer  |FK       |


# Materials

|Name       |Type        |Details  |
|-----------|------------|---------|
|id         |integer     |PK       |
|name       |varchar(50) |FK       |
|type       |varchar(50) |FK       |


# ProjMat (Join table)

|Name        |Type     |Details  |
|------------|---------|---------|
|id          |integer  |PK       |
|project_id  |integer  |FK       |
|material_id |integer  |FK       |

# Steps

|Name       |Type     |Details  |
|-----------|---------|---------|
|id         |integer  |PK       |
|project_id |integer  |FK       |
|step_no    |integer  |         |
|details    |text     |         |

# Files

|Name       |Type        |Details  |
|-----------|------------|---------|
|id         |integer     |PK       |
|project_id |integer     |FK       |
|name       |varchar(50) |         |
|url        |varchar(50) |         |
       
# Photos

|Name       |Type        |Details  |
|-----------|------------|---------|
|id         |integer     |PK       |
|project_id |integer     |FK       |
|name       |varchar(50) |         |
|url        |varchar(50) |         |



