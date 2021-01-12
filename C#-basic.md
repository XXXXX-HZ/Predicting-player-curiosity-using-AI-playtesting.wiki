Update()
// called every frame
// userd for regular updates such as: moving non-physsocs objects, simple Timers, receiving Input
// 根据每一帧的时间间隔来调用

Fixed update()
//Called every physics step
//FixedUpdate intervals are consistent
//Used for regualar updates such as : adjusting physics(Ridgidbody) objects
//最好用力定义移动


Awake(), start(). 脚本运行后只调用一次。 awake() 运行之前以及被调用了， start（）， 运行之后被调用一次

ctrl+ shift + M  启动向导

Input.GetKeyUp(Keycode.Space) // 按下空格，Input = true
{ 
    mylight.enabled = ! mylight.enabled;  // ! 设为非当前值 ； enabled. 控制game component的使用与否
}

void Update()
{
     if(Input.GetKey(Input.GetKeyUp(Keycode.UpArrow))
        transfrom.Translate(Vector3.forward * movespeed * Time.deltaTime;
        //当按上箭头的时候，game object 开始平移
        // Vector3.forward= Vector3(0, 0, 1)
        // 当你在Update()方法中将transform.translate(new vector3(1,0,0))更改成transform.translate(new vector3(1*Time.deltaTime,0,0))后，这个物体的位移就基本能按每秒一个单位的速度向X轴正方向进行位移. 因为update 按桢来计算，而每桢的时间不一样，用了乘time.daltaTime之后 确保每秒运动相同距离。

      if(Input.GetKey(Input.GetKeyUp(Keycode.LeftArrow))
        transfrom.Rotate(Vector3.forward * turnspeed * Time.deltaTime;
        // Rotate: represnets the axis around which to turn
}

Look at()  用于摄像头的脚本文件
Destroy:用于摧毁game component, game object. Deastroy(game component , 3f) 3秒之后移除
GetButton 和 GetKey：获取用于输入的按钮或键， 返回值 Ture . falase
GetAxis：获取基于轴的输入,返回值 为 浮点类型。 -1，1.
OnMouseDown：检测碰撞体或 GUI 元素上的鼠标点击。返回值 Ture . falase。
            void OnMouseDown()
           {      rb.AddForce(-tranform.forward* 500f;
                  rb.useGravity = true;
           }//鼠标点击，施加力

GetComponent：使用 GetComponent 函数来处理其他脚本或组件的属性，占用大量处理能力，建议在awake 跟start中使用。
           void Awake()
           {
            anotherScript = GetComponent<AnotherScript>(), <>让类型成为参数
           }

           void Start()
           {
           Debug.Log("The player's score is " + anotherScript.playerScore)
           }
           // Awake 里面提前调用其他脚本
           // Start 调用处理结果

Instantiate：在运行期间使用 Instantiate 创建预制件的克隆体
      public Rigidbody projectile;
      public Transform barrelEnd;
      Void Update()
      { 
            if (Input. GetButtonDown("Fire1"))
            {
               Rigidbody PrejectileInstance;
               PrejectileInstance = Instantiate(projectile, barrelEnd.postion, barrelEnd.rotation) as Rigidbody;// 建立克隆体，类型改为刚体，并定位
               PrejectileInstance.AddForce(barrelEnd.up * 350f); // 给刚体施加力
      }

Arrays: 使用数组将变量集合在一起以便于管理。
         public GameObject[] players;  建立一个类型为gameobject的 player 的数组
        
         void Start():
         {
              planyers = GameObject.FindGameObjectsWithTag("Player");  //找到 tag为“player”的game object  并赋予在数组之中
         }

Invoke：Invoke 函数可用于安排在以后的时间进行方法调用。 // 用于对时间敏感的系统

       pubulic GameObject tartget;
       
       Void start()
       { 
            Invoke("SpanwnObject", 2);  // 2S之后，运行函数 "SpanwnObject"
            // Invoke  只调用一次1次， InvokeRepeating 调用多次
            InvokeRepeating("SpanwnObject", 2, 1);  
            // 第一次是在开始2S之后，运行函数 "SpanwnObject"，之后每一次间隔 1秒
            CancelInvoke(string methodName); 
            // Cancels all Invoke calls with name methodName on this behaviour.
                
       }
      
       Void SpawnObject()
       {
             float x = Random.Range( -2.0f , 2.0f)
             float z = Random.Range( -2.0f , 2.0f)
             Instantiate(target, new Vector3(x,2,z), Quaternation.identity);// 生成一个game object
       }

Enumereration(枚举）：可用于创建相关常量的集合
          enum Direction{ N, E, S , W}


Switch 语句：Switch 语句的作用类似于简化条件。当您希望将单个变量与一系列常量进行比较时，这类语句很有用
           // s+ w+ tab 快捷方式

         public int intelligence = 5
         
         Void Greet()
         {
              switch (intelligence)
              {
                  case 5:
                    print(" statement ")
                    break;
                  case 4:
                    print(" statement ")
                    break;
                 default:
                    print(" Incorrect intelligence level ")
                    break;

              }
         }


