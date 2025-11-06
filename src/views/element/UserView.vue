<template>
  <el-container>
    <el-header style="font-size: 40px; background-color: rgb(238, 241, 246)">Quiz后台管理</el-header>
    <el-container>
      <el-aside width="200px" style="background-color: rgb(238, 241, 246)">
        <el-menu :default-openeds="['1']" :default-active="$route.path" router>
          <el-submenu index="1">
            <template slot="title">功能导航</template>
            <el-menu-item-group>
              <el-menu-item index="/user">
                <span>用户管理</span>
              </el-menu-item>
              <el-menu-item index="/question">
                <span>题库管理</span>
              </el-menu-item>
            </el-menu-item-group>
          </el-submenu>
        </el-menu>
      </el-aside>

      <el-main>
        <el-form :inline="true" :model="formInline" class="demo-form-inline">
          <el-form-item label="用户名">
            <el-input v-model="formInline.username" placeholder="请输入用户名"></el-input>
          </el-form-item>

          <el-form-item>
            <el-button type="primary" @click="onSubmit">查询用户</el-button>
          </el-form-item>

          <el-form-item>
            <el-button type="success" @click="onAddNewUser">新增用户</el-button>
          </el-form-item>
        </el-form>

        <el-table :data="tableData" style="width: 80%">
          <el-table-column label="注册日期" width="180">
            <template slot-scope="scope">
              <i class="el-icon-time"></i>
              <span style="margin-left: 10px">{{ scope.row.date }}</span>
            </template>
          </el-table-column>
          <el-table-column label="用户名" width="180">
            <template slot-scope="scope">
              <el-popover trigger="hover" placement="top">
                <p>用户名: {{ scope.row.name }}</p>
                <p>地址: {{ scope.row.address }}</p>
                <div slot="reference" class="name-wrapper">
                  <el-tag size="medium">{{ scope.row.name }}</el-tag>
                </div>
              </el-popover>
            </template>
          </el-table-column>
          <el-table-column label="密码" width="180">
            <template slot-scope="scope">
              <span style="margin-left: 10px">{{ scope.row.password }}</span>
            </template>
          </el-table-column>
          <el-table-column label="操作">
            <template slot-scope="scope">
              <el-button size="mini" @click="handleEdit(scope.$index, scope.row)">编辑</el-button>
              <el-button size="mini" type="danger" @click="handleDelete(scope.$index, scope.row)">删除</el-button>
            </template>
          </el-table-column>
        </el-table>

        <br />

        <el-pagination background layout="prev, pager, next" :total="1000">
        </el-pagination>

        <el-dialog title="新增用户" :visible.sync="dialogFormVisible">
          <el-form :model="form">
            <el-form-item label="用户名" :label-width="formLabelWidth">
              <el-input v-model="form.name" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="密码" :label-width="formLabelWidth">
              <el-input v-model="form.password" type="password" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="确认密码" :label-width="formLabelWidth">
              <el-input v-model="form.confirmpassword" type="password" autocomplete="off"></el-input>
            </el-form-item>
          </el-form>
          <div slot="footer" class="dialog-footer">
            <el-button @click="dialogFormVisible = false">取 消</el-button>
            <el-button type="primary" @click="dialogFormVisible = false">确 定</el-button>
          </div>
        </el-dialog>
      </el-main>
    </el-container>
  </el-container>
</template>

<script>
export default {
  data() {
    return {
      dialogFormVisible: false,
      formLabelWidth: '120px',
      form: {
        name: '',
        password: '',
        confirmpassword: ''
      },
      formInline: {
        username: ''
      },
      tableData: [
        {
          date: '2016-05-02',
          name: '张三',
          password: '123456',
          address: '上海市普陀区金沙江路 1518 弄'
        },
        {
          date: '2016-05-04',
          name: '李四',
          password: 'abcdef',
          address: '上海市普陀区金沙江路 1517 弄'
        },
        {
          date: '2016-05-01',
          name: '王二',
          password: 'qwerty',
          address: '上海市普陀区金沙江路 1519 弄'
        },
        {
          date: '2016-05-03',
          name: '赵五',
          password: 'admin123',
          address: '上海市普陀区金沙江路 1516 弄'
        }
      ]
    };
  },
  methods: {
    onAddNewUser() {
      this.dialogFormVisible = true;
    },
    onSubmit() {
      console.log('submit!', this.formInline.username);
    },
    handleEdit(index, row) {
      console.log('edit', index, row);
    },
    handleDelete(index, row) {
      console.log('delete', index, row);
    }
  }
};
</script>

<style>
.el-menu-item a {
  text-decoration: none;
  color: inherit;
  display: block;
  width: 100%;
}
</style>
