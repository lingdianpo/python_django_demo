# 项目相关命令
    
```python
    # 创建项目
    django-admin startproject config python_django_demo
    # 创建app
    python manage.py startapp app_demo
    # 运行项目
    python manage.py runserver 0.0.0.0:8082
    # 生成迁移文件命令
    python manage.py makemigrations
    # 运行迁移文件命令
    python manage.py migrate
    # 根据requirements.txt文件安装模块
    pip install -r requirements.txt
    #进入虚拟环境
    .\.venv\Scripts\activate
    # 退出虚拟环境
    deactivate
    # 将已经安装的package保存到requirements.txt文件
    pip freeze > requirements.txt


