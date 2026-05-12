# python-
#1.环境导入与连接配置
import pymssql
from tkinter import *
from tkinter import ttk, messagebox

# 数据库连接配置 (根据你的 sa 密码修改)

DB_CONFIG = {
    'host': '127.0.0.1',
    'user': 'sa',
    'password': '123456',
    'database': 'LabManagement',
    'charset': 'UTF-8'
}
#2.通用数据库操作函数
def run_sql(sql, params=None, fetch=False):
    """负责打开和关闭连接，执行SQL"""
    try:
        conn = pymssql.connect(**DB_CONFIG)
        cursor = conn.cursor()
        if params:
            cursor.execute(sql, params)
        else:
            cursor.execute(sql)

        if fetch:
            result = cursor.fetchall()
            conn.close()
            return result
        else:
            conn.commit()
            conn.close()
            return True
    except Exception as e:
        messagebox.showerror("数据库错误", f"详细信息: {e}")
        return None
#3.核心功能业务逻辑
def refresh_table():
    """板块功能：多表联查显示谁借了什么"""
    for item in tree.get_children():
        tree.delete(item)
    # 使用 JOIN 语句实现三表联查
    sql = """
    SELECT B.bname, I.iname, R.num, B.bdept 
    FROM BorrowRecord R
    JOIN Borrower B ON R.bid = B.bid
    JOIN Instrument I ON R.iid = I.iid
    """
    data = run_sql(sql, fetch=True)
    if data:
        for row in data:
            tree.insert('', 'end', values=row)


def add_record():
    """板块功能：添加借用关系 (Buyer_Good录入)"""
    v_bid = ent_bid.get().strip()
    v_iid = ent_iid.get().strip()
    v_num = ent_num.get().strip()

    if not v_bid or not v_iid:
        messagebox.showwarning("提示", "人员ID和仪器ID不能为空")
        return

    sql = "INSERT INTO BorrowRecord (bid, iid, num) VALUES (%s, %s, %s)"
    if run_sql(sql, (v_bid, v_iid, v_num)):
        messagebox.showinfo("成功", "借用记录已添加")
        refresh_table()
#4.GUI窗口与控件布局
def refresh_table():
    """板块功能：多表联查显示谁借了什么"""
    for item in tree.get_children():
        tree.delete(item)
    # 使用 JOIN 语句实现三表联查
    sql = """
    SELECT B.bname, I.iname, R.num, B.bdept 
    FROM BorrowRecord R
    JOIN Borrower B ON R.bid = B.bid
    JOIN Instrument I ON R.iid = I.iid
    """
    data = run_sql(sql, fetch=True)
    if data:
        for row in data:
            tree.insert('', 'end', values=row)


def add_record():
    """板块功能：添加借用关系 (Buyer_Good录入)"""
    v_bid = ent_bid.get().strip()
    v_iid = ent_iid.get().strip()
    v_num = ent_num.get().strip()

    if not v_bid or not v_iid:
        messagebox.showwarning("提示", "人员ID和仪器ID不能为空")
        return

    sql = "INSERT INTO BorrowRecord (bid, iid, num) VALUES (%s, %s, %s)"
    if run_sql(sql, (v_bid, v_iid, v_num)):
        messagebox.showinfo("成功", "借用记录已添加")
        refresh_table()
#5.按钮功能绑定
# --- 第一步：先创建主窗口 (必须在最前面) ---
root = Tk()
root.title("实验室仪器借用管理系统")
root.geometry("600x500")

# --- 第二步：再创建输入框和标签 ---
Label(root, text="借用人ID:").place(x=30, y=20)
ent_bid = Entry(root)
ent_bid.place(x=100, y=20, width=120)

# --- 第三步：最后创建按钮 (这时 root 已经定义好了，就不会报错了) ---
Button(root, text="提交借用", command=add_record, bg="lightgreen").place(x=450, y=20, width=100)

#6.表格设计与程序入口
# 表格列定义
cols = ("姓名", "仪器名称", "借用数量", "系别")
tree = ttk.Treeview(root, columns=cols, show='headings')
for col in cols:
    tree.heading(col, text=col)
    tree.column(col, width=140, anchor='center')

tree.place(x=20, y=120, width=560, height=350)

if __name__ == "__main__":
    # 提醒：运行前请确保 SQL 中已有 Instrument 和 Borrower 的基础数据
    refresh_table()
    root.mainloop()

