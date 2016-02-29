使用页面模板的问题
------------------------------

* HTML 页面中包含了代码，代码中又输出 HTML 内容，概念上或理解上就增加了复杂性，范例如：
  - marker like `<% ... %>` to mark code
  - print html in code like `<?php echo '<p>Hello World</p>'; ?>`

以下举例说明各种语言和web架构下使用页面模板的问题点

### a ruby example

```ruby
<%= form_for :article do |f| %>
  <p>
    <%= f.label :title %><br>
    <%= f.text_field :title %>
  </p>

  <p>
    <%= f.label :text %><br>
    <%= f.text_area :text %>
  </p>

  <p>
    <%= f.submit %>
  </p>
<% end %>
```

remarks:

* 创造了自己的语法，f.label, f.text_field 等等，重复造轮子
* 讨厌丑陋的 `<%= expression %> 和 <% statement %>`