## 创建模版
   微信公众平台中有很多 模版库，当然实际业务中 我们的模版是需要定制的，后台也给予了创建模版的功能
   
   1. 创建模版
   2. 获取模版id
   3. 配置模版 发送

## 具体的实现
   大致操作流程  区分消息通知的类型： 1.**实时推送**  2.**定时推送**

   ### 实时推送
      获取formid --》组合模版发送数据 --》调用推送api
      获取formid 需要借助小程序的form表单提交 form 开启 report-submit="true" 
      绑定 bindsubmit 触发方法，表单的提交采用form中的 button 触发 
     代码如下>
      `<form bindsubmit="formSubmit" report-submit="true">
           <button formType="submit">Submit</button>
       </form>`