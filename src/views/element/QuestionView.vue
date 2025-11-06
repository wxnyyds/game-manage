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
          <el-form-item label="题目">
            <el-input v-model="formInline.keyword" placeholder="请输入题目关键词"></el-input>
          </el-form-item>

          <el-form-item>
            <el-button type="primary" @click="onSubmit">查询题目</el-button>
          </el-form-item>

          <el-form-item>
            <el-button type="success" @click="onAddNewQuestion">新增试题</el-button>
          </el-form-item>
        </el-form>

        <el-table :data="tableData" style="width: 80%">
          <el-table-column label="编号" width="80">
            <template slot-scope="scope">
              <span style="margin-left: 10px">{{ scope.row.id }}</span>
            </template>
          </el-table-column>
          <el-table-column label="题目" width="260">
            <template slot-scope="scope">
              <div class="name-wrapper">
                <span style="margin-left: 10px">{{ scope.row.question }}</span>
              </div>
            </template>
          </el-table-column>

          <el-table-column label="选项" width="300">
            <template slot-scope="scope">
              <span style="margin-left: 10px">{{ scope.row.options }}</span>
            </template>
          </el-table-column>

          <el-table-column label="答案" width="180">
            <template slot-scope="scope">
              <span style="margin-left: 10px">{{ scope.row.answer }}</span>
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

        <el-dialog title="新增试题" :visible.sync="dialogFormVisible">
          <el-form :model="form">
            <el-form-item label="题目" :label-width="formLabelWidth">
              <el-input v-model="form.question" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="选项A" :label-width="formLabelWidth">
              <el-input v-model="form.optiona" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="选项B" :label-width="formLabelWidth">
              <el-input v-model="form.optionb" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="选项C" :label-width="formLabelWidth">
              <el-input v-model="form.optionc" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="选项D" :label-width="formLabelWidth">
              <el-input v-model="form.optiond" autocomplete="off"></el-input>
            </el-form-item>

            <el-form-item label="答案" :label-width="formLabelWidth">
              <el-input v-model="form.answer" autocomplete="off"></el-input>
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
        question: '',
        optiona: '',
        optionb: '',
        optionc: '',
        optiond: '',
        answer: ''
      },
      formInline: {
        keyword: ''
      },
      tableData: [
        {
          id: '1',
          question: '中国的首都是哪座城市？',
          options: '北京，上海，广州，深圳',
          answer: '北京'
        },
        {
          id: '2',
          question: '太阳系中最大的行星是哪一颗？',
          options: '水星，金星，木星，土星',
          answer: '木星'
        },
        {
          id: '3',
          question: 'HTML 用于创建什么类型的文件？',
          options: '图像文件，音频文件，网页，数据库',
          answer: '网页'
        },
        {
          id: '4',
          question: '下列哪一个是前端框架？',
          options: 'Vue，Python，MySQL，Docker',
          answer: 'Vue'
        }
      ]
    };
  },
  methods: {
    onAddNewQuestion() {
      this.dialogFormVisible = true;
    },
    onSubmit() {
      console.log('submit!', this.formInline.keyword);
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
