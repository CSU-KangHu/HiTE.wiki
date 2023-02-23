# 1. 在docker hub上注册一个账号

## 1.1 将项目上传至bioconda

### 1.1.1 将项目打包，上传至pypi

#### 1.1.1.1 注册pypi账号 [https://pypi.org](https://pypi.org)

#### 1.1.1.2 打包项目:在项目的根目录建立setup.py。示例内容：
```text
import setuptools

with open("README.md", "r") as fh:
    long_description = fh.read()

setuptools.setup(
    name="example-pkg-YOUR-USERNAME-HERE", # Replace with your own username
    version="0.0.1",
    author="Example Author",
    author_email="author@example.com",
    description="A small example package",
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/pypa/sampleproject",
    packages=setuptools.find_packages(),
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires='>=3.6',
)
```

详细打包教程可访问[Python官方文档-Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/)

脚本配置完成后可以先使用工具进行检查：

`python setup.py check`

如果没有输出问题，正式进行打包：

`python setup.py sdist bdist_wheel`

生成的包在./dist目录下。

上传
使用twine来发布Python包到PyPI，执行命令后程序会要求您输入用户名和密码：

`twine upload dist/*`