2021.2.26
# UI界面
利用Swing控件实现界面  
![](https://github.com/ddzhang2020/image/blob/main/chatUI.png)    
* JFrame：顶层容器，设计窗口界面
* JTextArea：允许用户输入多行文本信息    
* JTextField：是一个轻量级组件，它允许编辑单行文本，用来发送的消息。
* JButton：发送按钮，需要注册监听事件
# 通信
## 1. Socket
Socket是网络编程中最基本的通信接口，常用的网络辅助类，比如URL等之类，其底层还是基于Socket来实现的。      
Socket是TCP/IP协议的一个十分流行的编程界面，一个Socket由一个IP地址和一个端口号唯一确定。     
Socket，形象来说，就是连接通信的两端，比如这样 S<==>S，中间的通道就是网络了。   
使用Socket编程实现数据的交互需要经历以下几个步骤：
1. 创建Socket:  
Socket socket = new Socket("host",port);  
2. 打开IO流：     
PrintWriter out = new PrintWriter(socket.getOutputStream(),true);//输出流   
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()))//输入流      
注:socket属于服务器，那么socket的方法getOutputStream就是向客户端输出数据，getInputStream获取客户端传过来的数据   
3. 进行数据的交互   
 out.print();        
 in.read();  
4. 关闭Socket   
  socket.close();
## 2. 服务器端和客户端
* 服务器：Server 端主要是利用ServerSocket的accept方法来等待客户端的连接，如果客户一直没有连接，则会在这里等待，直到客户端请求到来。
* 客户端：就是一个Socket，当客户端请求到来的时候，accept会返回一个Socket对象， 这就是S<==>S中的左边那个S了，可以利用其InputStream和OutputStream来进行读写了，读就是接收信息，而写就是回复信息。   
客户端定义一个连接的地址和端口，地址表明是网络中哪一台主机，而端口则表明了是主机中的那个应用程序，很显然就是上面Server这个应用，因为其定义了其等待监听的端口就是9999。当创建了一个Socket对象，并指定了地址和端口的时候，其实就已经发送了一个请求去对应的Server，请求连接，而如果连接成功，就可以继续下去，不然直接抛出异常。当然，这里连接成功，必须是Server先在监听了。    
![](https://github.com/ddzhang2020/image/blob/main/socket(TCP).png)    
# 两个客户端进行通信
* 服务器完成信息转发
1. 把服务器得到的每个socket和客户端保存在Hashmap，用客户的ID标识该socket    
2.  
     
     
2021.3.22
# 具体实现（多客户端聊天）：
## 窗口
* 要求文本域区域不能编辑     
jta.setEditable(false);   
* JScrollPane面板带有滚动条，可显示大于面板窗口大小的界面，但只能放置一个组件         
将JTextArea置于JScrollPane面板中，使文本域可显示更多的聊天消息   
`//The JScrollPane panel is a panel with scroll bars`     
    `private JScrollPane jsp = new JScrollPane(jta); ` 
## 通信
![](https://github.com/ddzhang2020/image/blob/main/socket(TCP).png) 
### 创建客户端     
* 初始化客户端窗口     
* 对输入消息的文本框和"send"按钮注册相同的监听器，使得按回车或者“send”按钮都能发送消息   
判断输入内容是否为空，若为空则不发送
* 建立通信
1. 创建Socket:  
Socket socket = new Socket("host",port); //指定服务器主机号和端口号
* 设置isConn变量作为是否连接的标志，同时作为客户端等待接收服务器端消息的循环条件，避免永真循环
2. 打开IO流：     
DataOutputStream dos = new DataOutputStream(s.getOutputStream());//输出流     
DataInputStream dis = new DataInputStream(s.getInputStream());//输入流   
3. 进行数据的交互    
dos.writeUTF(sm);     
dis.readUTF()；  
* 通过监听器将发送的消息显示在文本域中，并将文本框内容清空   
* 接收消息通过一个多线程类，为每一个客户端创建一个接收消息的线程，互不干扰，并将接收到的消息显示在文本域中
4. 关闭Socket   
 socket.close();         
### 创建服务器端      
* 初始化服务器窗口  
* 建立通信
1. 创建ServerSocket:  
ServerSocket ss = new ServerSocket(port);    
Socket s = ss.accept();         
* 设置isStart变量作为服务器是否开启的标志，同时作为监听客户端连接请求和等待客户端发送消息的循环条件，避免永真循环
* 创建一个ArrayList集合，使用集合管理多个连接上服务器的客户端，每个客户端连接成功都会在集合中增加一个相应的对象，并在文本域中显示相应的提示消息   
`cclist.add(new ClientConn(s, jta, isStart, cclist));`      
`jta.append("一个客户端连接服务器：" + s.getInetAddress() + "/" + s.getPort() + "\n");`
2. 打开IO流：     
DataOutputStream dos = new DataOutputStream(s.getOutputStream());//输出流     
DataInputStream dis = new DataInputStream(s.getInputStream());//输入流   
3. 进行数据的交互    
dos.writeUTF(sm);     
dis.readUTF()；  
* 集合中添加的对象是一个多线程类的对象，当服务器和某个客户端形成一个连接时（socket），服务器端就单开一个线程，让这个线程与该客户端通信    
* 接收：每接收到一条消息就显示在文本域中    
* 转发：迭代器遍历已连接客户端集合，把收到的消息转发给除发送消息的客户端以外的其他所有客户端    
    `//traverse cclist,call the send method on each client`

                Iterator<ClientConn> ico = cclist.iterator();

                while (ico.hasNext()) {

                    ClientConn cco = ico.next();

                    if(cco.s.getPort() !=s.getPort()){

                        cco.send(sms);

                    }

                }
  
* 聊天记录保存：服务器端创建一个文本文件，使用FileWriter类将每次接收到的客户端消息写入该文本文件     
FileWriter 类从 OutputStreamWriter 类继承而来。该类按字符向流中写入数据。    
4. 关闭Socket   
 socket.close();    
## 消息显示在左右两侧   
* 由于ScroolPane面板只能添加一个组件，考虑添加一个JPanel面板，面板格局设置为GridLayout，行设为0，列设为2   
* 将收发的消息内容显示在JLable组件上 ，在面板上动态加载JLable    
* 动态加载  
1. repaint()方法是重绘，而validate()是重载，一般来说，从一个容器中删除某个组件需要调用repaint()，而把某个组件添加到某一容器中，则需调用validate()。 
2. Swing中事件处理和绘画代码都在一个单独的线程中执行，这个线程就叫做事件分发线程。这就确保了事件处理器都能串行的执行，并且绘画过程不会被事件打断。     
SwingUtilities类提供了两个方法：invokeLate和invoteAndWait，它们都使事件派发线程上的可运行对象排队。当可运行 对象排在事件派发队列的队首时，就调用其run方法。其效果是允许事件派发线程调用另一个线程中的任意一个代码块      
3. 可以从任何线程中调用invokeLater来请求事件分发线程以运行某段代 码。你必须将这段代码放入一个Runnable对象的run方法中，并将该指定Runnable对象作为参数传递给invokeLater。 invokeLater函数会立即返回，不会等到事件分发线程执行完这段代码。       
   
`    SwingUtilities.invokeLater(new Runnable() {

                    public void run() {

                        pLable.add(new JLabel("  "));

                        pLable.add(new JLabel(time + "     " + sm));

                        pLable.validate();

                        //pLable.repaint();

                    }

                });`
   

`SwingUtilities.invokeLater(new Runnable(){

            public void run() {

                pLable.setVisible(true);

            }

        });`
       
2021.4.2
# 改进  
### 消息左右显示  
* 将加载label的panel容器的格局设置为固定行数一列的gridLayout布局
* 组件重加载常用方法：
  * repaint()：repaint 对组件进行重绘，比如一个panel，当你remove掉panel里面的一个组件时，你必须调用repaint方法才能对panel进行重绘，进行刷新，你想要删除的组件才能在界面上消失。告诉Swing窗口的区域很脏(这是擦除被removeAll()删除的旧孩子的图像所必需的)。     
  * validate()：在Swing中创建Component时，它不是valid有效的属性false。当一个组件的宽度，高度，位置和东西已经确定时，该组件被认为是有效的。这通常通过validate()直接或间接调用他们的方法来完成。当我们调用validate()容器时，它将通过调用它的doLayout()方法来验证容器（如果它是无效的），通常会调用它LayoutManager。现在，放置在此容器上的每个子项将以递归方式进行验证，以便整个树将被布局并且将变为有效。 validate()方法一旦被调用就立刻改变该容器内所有组件的大小在java.awt.Container中定义的。     
  * revalidate()：告诉布局管理器重新计算布局(添加组件时这是必需的)。对组件进行验证，比如一个panel，当你remove掉panel里面的一个组件时，当你调用revalidate方法后，panel的布局会把剩下来的组件重新布局一次。并不是马上改变组件大小[/color],而是标记该组件需要改变大小,这样就避免了多个组件都要改变大小时带来的重复计算,在javax.swing.JComponent中定义的。    
    
### 关闭流和连接
1. Java的socket是一个全双工套接字，任何的输入流或输出流的close()都会造成Socket关闭，即输入流或者输出流只要一者关闭，两个流以及socket都不可以用了。    
2. 最好的做法是，要关闭则一起关闭：   
如：   
`inA.close();   `     
`outA.close();   `     
`socket.close();`       