创建属性：创建属性以访问类中的成员变量（字段）
        属性（Property）的访问器（accessor）包含有助于获取（读取或计算）或设置（写入）属性的可执行语句。访问器（accessor）声明可包含一个 get 访问器、一个 set 访问器，或者同时包含二者.
        // 声明类型为 string 的 Code 属性  // get  只读  set 只写
         public string Code
           {
                 get
           {
              return code;
            }
                 set
             {
                code = value;
             }
            }
// prop + tap 快捷创建

三元运算符：利用三元运算符建立简单、简写的 IF-ELSE 逻辑条件。
Boolean  ?  true expression :  false expression
eg:  message = health >0 ? " player is Alive" :  "Player is dead" ;

TBC:
https://www.bilibili.com/video/BV1f5411G7bp/ 



