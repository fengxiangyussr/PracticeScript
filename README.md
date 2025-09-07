# Python 练习项目

这是一个用于学习和练习 Python 的个人项目。

## 开始

### 环境设置

1.  **创建虚拟环境**

    ```bash
    python -m venv .venv
    ```

2.  **激活虚拟环境**

    -   **Windows:**
        ```bash
        .\.venv\Scripts\activate
        ```
    -   **macOS/Linux:**
        ```bash
        source .venv/bin/activate
        ```

3.  **安装依赖**

    ```bash
    pip install -r requirements.txt
    ```

## 用法

项目中的 Python 脚本位于 `src` 目录下。你可以通过以下方式运行它们：

```bash
python src/your_script_name.py
```

## 项目结构

-   `src/`: 存放主要的 Python 源代码。
-   `config/`: 存放配置文件。
-   `requirements.txt`: 项目依赖库列表。
-   `.venv/`: Python 虚拟环境目录。
