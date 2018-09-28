<p><span style="color: rgb(0,0,0);"><ac:structured-macro ac:name="toc" ac:schema-version="1" ac:macro-id="de579fae-adc9-4668-a8a2-ae9364231f9a" /></span></p>
<h1><span style="color: rgb(0,0,0);">Task概述</span></h1>
<p><span style="color: rgb(0,0,0);">DataLink真正执行数据同步任务的是每一个具体的Task，由Task从某一个固定类型的数据源读取数据，并同步到若干个目标端数据源，即为一对多的关系。我们将源端数据源类型规定为Task的类型，系统目前支持的Task类型有：MYSQL, FLEXIBLEQ, HBASE，支持同步到的目标端数据源类型有：Rdbms、ElasticSearch、Hdfs、HBase、FlexibleQ、SDDL。</span></p>
<h1><span style="color: rgb(0,0,0);">Task生命周期</span></h1>
<p><span style="color: rgb(0,0,0);"><ac:image ac:height="400"><ri:attachment ri:filename="2-Task模型 - 副本dfsdfs.png" /></ac:image></span></p>
<div>
<p><span style="color: rgb(0,0,0);">上图展示了Task进行一次数据同步的流程。</span></p>
<ul>
<li><span style="color: rgb(0,0,0);">【类拥有关系】</span><br /><span style="color: rgb(0,0,0);">&gt; WorkerTaskContainer为Task的执行入口类，负责管理WorkerTaskReader和WorkerCombinedTaskWriter的生命周期；WorkerCombinedTaskWriter负责管理多个WorkerTaskWriter；WorkerTaskReader和WorkerTaskWriter分别管理TaskReader和TaskWriter的生命周期。</span></li>
<li><span style="color: rgb(0,0,0);">【Task同步流程】</span><br /><span style="color: rgb(0,0,0);">&gt; 同步流程从WorkerTaskReader发起，由TaskReader从某个类型的数据源拉取数据，或者收到数据源推送的数据，然后将数据put到队列中，进行callback等待；WorkerCombinedTaskWriter负责从队列take数据，再分别存储到与它所管理的各个WorkerTaskWriter所共享的队列中，进行callback等待；然后，每个WorkerTaskWriter从队列中take数据，由各个TaskWriter根据数据的Record类型加载对应的Handler，等所有Handler处理完数据后，不论同步成功或失败都进行callback通知，结束所有队列的等待；最后，TaskReader进行判断，如果成功则执行commit，然后发起下一轮同步，如果失败则执行rollback，然后重试。</span><br /><span style="color: rgb(0,0,0);">【注】在Task的Reader和Writer为一对多的情况下，除了第一个Writer用Reader直接传过来的RecordChunk，其他Writer要copy一份RecordChunk来用，而copyRecordChunk使用反射实现，比较耗费系统资源，所以，如果是数据量较大且性能要求较高的同步场景，不建议使用一对多。</span></li>
<li><span style="color: rgb(0,0,0);">【Task生命周期】</span><br /><span style="color: rgb(0,0,0);">&gt; TargetState</span><br /><span style="color: rgb(0,0,0);">Task的目标状态，包括STARTED和PAUSED两种，用于在在Manager端控制Task的运行状态。</span><span style="color: rgb(0,0,0);"><br />&gt; TaskStatus</span><br /><span style="color: rgb(0,0,0);">Task的实际运行状态类，包括UNASSIGNED、PREPARING、RUNNING、PAUSED、FAILED五种状态以及executionId、generation、startTime、workerId等运行属性，会随Task的启动注册到ZK，用于监控Task的当前运行状态信息。</span><br /><span style="color: rgb(0,0,0);">例，id=10的Task在ZK上的Status节点路径为&ldquo;/datalink/tasks/10/status&rdquo;，节点内容如下图所示：</span><br /><span style="color: rgb(0,0,0);"><ac:image ac:height="130"><ri:attachment ri:filename="status节点.png" /></ac:image></span><br /><span style="color: rgb(0,0,0);">&gt; Task生命周期</span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">Task的实际运行状态默认值设置为UNASSIGNED。Task启动时，首先进入Prepare阶段，即在ZK添加Task的status节点，<span style="color: rgb(0,0,0);">并将</span>运行状态更新为PREPARING。</span></span><span style="color: rgb(0,0,0);">Prepare成功之后，判断Task的目标状态，若<span style="color: rgb(0,0,0);">目标状态为</span>PAUSED，则<span style="color: rgb(0,0,0);">将</span>status节点的运行状态更新为PAUSED，同时Task线程阻塞；若目标状态为STARTED，则<span style="color: rgb(0,0,0);">将</span>status节点的运行状态更新为RUNNING，同时Task正常运行。如果Task在运行过程中出现异常，且Task未被cancelled，则<span style="color: rgb(0,0,0);">将</span><span style="color: rgb(0,0,0);">status节点的运行状态更新为</span>FAILED，同时将异常堆栈发送到ZK，阻塞等待直到触发stopTask。stopTask完成之后，便会remove掉Task的status节点。在上述过程中，由<span style="color: rgb(0,0,0);">TaskStatusListener负责监听并通知系统对ZK的status节点做相应的<span style="color: rgb(0,0,0);">状态变更</span>。</span></span></li>
<li><span style="color: rgb(0,0,0);">【Task状态监控报警】</span><span style="color: rgb(0,0,0);"><br /></span><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">在Task生命周期中，对其运行状态的监控与报警有如下几种情况：</span></span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">&gt; 在Task启动之前的Prepare阶段，在添加status节点时，若发现ZK上已存在该节点，说明该Task正在其他地方运行，则抛出TaskConflictException</span><span style="color: rgb(0,0,0);">异常，并每秒进行一次重试，如果重试时间已经超过了ZK的会话超时时间，则触发报警，并继续重试，直到Task重复运行的情况消失。</span></span></span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">&gt; 除了Task运行冲突异常监控报警，TaskStatusMonitor还对Task的实际运行状态进行监控，</span></span></span><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">当出现以下三种情况之一时，触发报警：</span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">（1）Task的目标状态<span style="color: rgb(0,0,0);">和</span><span style="color: rgb(0,0,0);">运行状态</span>不一致（正常情况下，目标状态STARTED对应运行状态RUNNING，目标状态PAUSED对应运行状态PAUSED）；</span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">（2）Task的status节点消失，运行状态变为UNASSIGNED；</span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">（3）Task出现异常，运行状态变为FAILED。</span></span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">并且，如果Task的目标状态为STARTED而运行状态为FAILED时，会重启Task，即</span></span></span>结束线程，重新启动<span style="color: rgb(0,0,0);">。</span></li></ul>
<h1><span style="color: rgb(0,0,0);">TaskContext&amp;TaskSession</span></h1>
<ul>
<li><span style="color: rgb(0,0,0);">【TaskContext】</span><br /><span style="color: rgb(0,0,0);">&gt; 每个Task都会绑定一个TaskContext，通过context可以实现Task和Runtime之间的交互，可以供TaskReader和TaskWriter随时获取Task的Id、ExecutionId、Service、Global-Session、Global-Attributes与开启Session功能。TaskContext的生命周期和Task的运行生命周期保持一致，当Task启动时TaskContext随之创建，当Task关闭时TaskContext也随之销毁。TaskAttributes和TaskContext的生命周期是一致的，主要用来支持Task整个生命周期内的数据共享。而TaskSession是会话级的数据共享机制，完成一次RecordChunk数据同步的过程定义为一次会话，TaskSession的生命周期即为一次数据同步。</span></li></ul>
<ul>
<li><span style="color: rgb(0,0,0);">【TaskSession】</span><br /><span style="color: rgb(0,0,0);">&gt; 如上图所示，TaskSession主要用来支持一次数据同步过程中的数据共享，即TaskReader和TaskWriter之间可以通过TaskSession共享数据，而TaskReaderSession和TaskWriterSession则分别供TaskReader和TaskWriter用于其内部共享数据。一次会话的起始和结束均为TaskReader，所以，在此触发TaskSession的begin操作（首先进行reset）。</span></li>
<li><span style="color: rgb(0,0,0);">【TaskSession应用示例】</span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">&gt;&nbsp;MySQL-Reader插件dump获取到的原始数据：存入TaskReaderSession中的key为MESSAGE_KEY，value为本次同步fetch到的原始数据，并根据需要进行dump。</span><br /></span><span style="color: rgb(0,0,0);">&gt;&nbsp;Reader端和Writer端各自的数据同步性能统计：存入TaskReaderSession中的key为ReaderStatistic，TaskWriterSession中的key为WriterStatistic，value分别为各自的统计指标，通过<span style="color: rgb(0,0,0);">在程序中按需存取，计算到</span>本次同步的Record数量、延迟时间、load时间、TPS等，为Task的性能监控提供基础数据。</span><br /><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">&gt; 映射拦截器OrderEntRecordInterceptor：该拦截器的作用是拦截非企业订单，只同步企业订单。存入TaskWriterSession中的key为PREFIX+id，value为企业订单id的值，当同步订单子表数据时，只有子表的订单id在session中存在，才进行同步。这样利用TaskSession，并依赖主表子表关系，可以</span><span style="color: rgb(0,0,0);">实现企业订单的快速过滤，提高了同步效率。</span><br /></span></li></ul>
<h1><span style="color: rgb(0,0,0);">Task消费位点管理机制</span></h1>
<ul>
<li><span style="color: rgb(0,0,0);">【TaskPositionManager】</span><br /><span style="color: rgb(0,0,0);">PositionManager是Datalink提供的一个公用的数据同步位点管理组件，负责查询、更新消费位点。如果TaskReader有自己的位点管理机制，用自己的机制即可。TaskPositionManager是PositionManager的默认实现，启动和停止跟随Worker主线程，其主要功能如下：</span><br /><span style="color: rgb(0,0,0);">&gt; 查询消费位点主要用于实时监控Task的同步情况（当前消费位点）；</span><br /><span style="color: rgb(0,0,0);">&gt; 更新消费位点有定时更新和实时更新两种。正常同步过程中采用定时更新，首先将每个Task的位点变更信息存入内存，然后每隔1秒将内存中Task的最新位点信息持久化到ZK节点（多次变更只刷一次），表示当前已经消费到的位置。在重启Task时可以重置消费位点，因此采用实时更新，使其启动之后能够从正确的位点开始消费。<br />&gt; 例，id=10的Task在ZK上的Position节点路径为&ldquo;/datalink/tasks/10/position&rdquo;，节点内容如下图所示：</span><br /><span style="color: rgb(0,0,0);"><ac:image ac:height="132"><ri:attachment ri:filename="position.png" /></ac:image></span></li>
<li><span style="color: rgb(0,0,0);">【位点管理机制应用示例】</span><br /><span style="color: rgb(0,0,0);">&gt;&nbsp;Task的消费位点变更发生在一次同步成功之后。Reader端进行commit时，会判断是否自带commit机制，若有，则Reader插件自己进行commit和刷新位点；若没有，则使用DataLink公用的位点管理机制刷新ZK的位点信息。一般情况下，具体的Reader插件不需要实现commit功能，由DataLink框架自动记录records消费的偏移量；若需要在自己系统内部存储偏移量，则可以选择实现commit功能。</span><br /><span style="color: rgb(0,0,0);">&gt; DataLink的MySQL-Reader插件选择使用canal自带的位点更新机制，同时自定义CanalTaskMetaManager，重写了canal自带的MetaManager，将canal的消费位点纳入统一管理。</span><br /><span style="color: rgb(0,0,0);">&gt; DataLink的HBase-Reader插件和Fq-Reader插件均使用自己的位点管理机制。</span></li></ul>
<h1><span style="color: rgb(0,0,0);">Task配置信息管理机制</span></h1>
<ul>
<li><span style="color: rgb(0,0,0);">【TaskConfigManager】<br class="_mce_tagged_br" />&gt;&nbsp;TaskConfigManager是Task配置信息管理器，负责发现Task配置变更并进行事件通知，并以组为单位进行监控管理，不属于本组的变更不予关注。</span><br /><span style="color: rgb(0,0,0);">&gt; TaskConfigManager随Worker线程启动后，首先进行强制refresh，初始化本组的taskConfigList和version，获取最新配置。然后开始每隔500ms循环刷新Task配置信息，若version发生变化，则通过TaskConfigUpdateListener通知系统做相应的处理：若有Task新增或删除，则触发分组进行ReBalance；若有Task参数配置更新（包括Task参数、Reader参数或者Writer参数的变化），则重启Task；若有Task目标状态更新，则更新Task的目标状态，并对mustRestartWhenPause == true类型的Task进行重启（具体原因请见Task常用参数）。</span></li></ul>
<h1><span style="color: rgb(0,0,0);">LeaderTask机制</span></h1>
<p><span style="color: rgb(0,0,0);">MYSQL类型数据同步，DataLink的Task和Reader端的数据源是一对一的关系，一个同步任务对应一个Task的配置信息。但是分布式集群的同步，例如HBASE，DataLink的Task模拟是HBASE的从集群，与Reader端的HBASE集群是多对一的关系，若为每个Task进行一次配置，同步将过于繁琐。因此针对集群对集群、需要多个Task的数据同步模型，引入LeaderTask机制，简化Task配置。</span></p>
<ul>
<li><span style="color: rgb(0,0,0);">【LeaderTask机制应用示例】</span><br /><span style="color: rgb(0,0,0);">&gt; 每个要同步的HBASE集群对应Reader端一个<label class="col-sm-5 control-label no-padding-right" style="text-align: right;">Repl-ZNode-Parent，</label>同一ZNode下的所有Task模拟的是一个HBASE从集群，每个Task模拟的是一个RegionServer，其中创建的第一个Task是LeaderTask。</span><br /><span style="color: rgb(0,0,0);">&gt; 所有Task的相关配置，包括同步映射和Task监控等，只需要在LeaderTask上配置即可，其它FollowerTask会复用LeaderTask的配置信息。</span><br /><span style="color: rgb(0,0,0);">&gt; Repl-ZNode-Parent为/hrdl_188_hbase_0.98的Task节点如下图所示：<br /><ac:image ac:height="250" ac:width="178"><ri:attachment ri:filename="TIM截图20180621192907.png" /></ac:image><br /></span></li></ul>
<h1><span style="color: rgb(0,0,0);">Task常用参数</span></h1>
<ul>
<li>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">【Task基本参数】</span></p>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">Task基本参数是DataLink所有类型Task的通用参数。</span></p>
<table class="wrapped"><colgroup><col /><col /><col /><col /></colgroup>
<tbody>
<tr>
<th><span style="color: rgb(0,0,0);">Task基本参数</span></th>
<th><span style="color: rgb(0,0,0);">参数描述</span></th>
<th><span style="color: rgb(0,0,0);">默认值</span></th>
<th><span style="color: rgb(0,0,0);">备注</span></th></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">id</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Task在数据库中的唯一标识</span></p></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">groupId</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Task所属分组的id</span></p></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">每个Task必须且只能属于一个分组</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">TaskType</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Task的类型</span></p></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">按照Reader端类型划分为三种：MYSQL, FLEXIBLEQ, HBASE;</span></td></tr>
<tr>
<td colspan="1"><span style="color: rgb(0,0,0);">mustRestartWhenPause</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">mustRestartWhenPause==true时， <br />若Task的目标状态被置为PAUSED，则必须重启Task</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">HBASE</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">TaskType中的一个公用方法属性</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">TargetState</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Task的目标状态</span></p></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">STARTED,PAUSED;</span></td></tr>
<tr>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">TaskStatus</span></p></td>
<td colspan="1"><span style="color: rgb(0,0,0);">Task的当前状态信息</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">无</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">UNASSIGNED,PREPARING,RUNNING,PAUSED,FAILED;<br />当前状态与运行信息均在ZK上注册，显示Task的当前运行状况</span></td></tr>
<tr>
<td colspan="1"><span style="color: rgb(0,0,0);">readerMediaSourceId</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">Task所关联的Reader的数据源id</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">无</span></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">taskParameter</span></p></td>
<td><span style="color: rgb(0,0,0);">Task的参数</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">目前只有taskId</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">taskReaderParameter</span></p></td>
<td><span style="color: rgb(0,0,0);">Task的Reader插件的基本参数</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">PluginReaderParameter类型，</span>
<p><span style="color: rgb(0,0,0);">不同的Reader插件可以定义各自的扩展参数</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">taskWriterParameter</span></p></td>
<td><span style="color: rgb(0,0,0);">Task的Writer插件的基本参数</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td>
<p><span style="color: rgb(0,0,0);">List&lt;PluginWriterParameter&gt;类型，</span></p>
<p><span style="color: rgb(0,0,0);">不同的Writer插件可以定义各自的扩展参数<br /></span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">isLeaderTask</span></p></td>
<td><span style="color: rgb(0,0,0);">Task是否为LeaderTask</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">适用于集群类型的Task</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">leaderTaskId</span></p></td>
<td><span style="color: rgb(0,0,0);">是FollowerTask时，其LeaderTask的id</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">适用于集群类型的Task</span></td></tr>
<tr>
<td><span style="color: rgb(0,0,0);">version</span></td>
<td><span style="color: rgb(0,0,0);">Task配置的版本</span></td>
<td><span style="color: rgb(0,0,0);">无</span></td>
<td><span style="color: rgb(0,0,0);">即整个分组配置的版本</span></td></tr></tbody></table>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">【注】HBASE类型的Task被设为mustRestartWhenPause==true的原因：</span></p>
<p><span style="color: rgb(0,0,0);">&gt; Task被置为PAUSE之后，其ZK节点还存在，因此HBase-Master会继续往Task推送Log，但是Task收到Log之后会阻塞住，HBase-Master等待超时，继续推，再等待超时。从实际测试结果来看，此Task会导致所有Task的同步出现严重延迟。所以必须重启改Task，WorkerTaskReader检测到PAUSE状态，会阻塞在HBase-Reader启动之前，这样Task便不会在ZK注册，避免HBase-Master往Task推送Log，同时降低系统资源的占用。</span></p></li></ul>
<div><span style="color: rgb(0,0,0);"><br /></span></div>
<ul>
<li><span style="color: rgb(0,0,0);">【插件基本参数】</span><br />
<p><span style="color: rgb(0,0,0);">PluginParameter是DataLink所有插件的通用参数，PluginReaderParameter和PluginWriterParameter均继承了PluginParameter。</span></p>
<table class="wrapped"><colgroup><col /><col /><col /><col /></colgroup>
<tbody>
<tr>
<th><span style="color: rgb(0,0,0);">PluginParameter参数</span></th>
<th><span style="color: rgb(0,0,0);">参数描述</span></th>
<th><span style="color: rgb(0,0,0);">默认值</span></th>
<th><span style="color: rgb(0,0,0);">备注</span></th></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">pluginName</span></p></td>
<td><span style="color: rgb(0,0,0);">插件的名字</span></td>
<td><span style="color: rgb(0,0,0);">插件自定义</span></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">pluginClass</span></p></td>
<td><span style="color: rgb(0,0,0);">插件的实现类</span></td>
<td><span style="color: rgb(0,0,0);">插件实现类的路径</span></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">pluginListenerClass</span></p></td>
<td><span style="color: rgb(0,0,0);">插件的Listener实现类</span></td>
<td><span style="color: rgb(0,0,0);">插件Listener实现类的路径</span></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">supportedSourceTypes</span></p></td>
<td><span style="color: rgb(0,0,0);">插件支持的数据源类型</span></td>
<td><span style="color: rgb(0,0,0);">不同的插件支持不同的数据源类型</span></td>
<td><span style="color: rgb(0,0,0);">可以为多个，例如Rdbms-Writer支持的类型有</span><br /><span style="color: rgb(0,0,0);"> MYSQL、SQLSERVER、POSTGRESQL、SDDL</span></td></tr>
<tr>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">perfStatistic</span></p></td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">是否开启性能统计</span></p></td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">false</span></p></td>
<td colspan="1"><span style="color: rgb(0,0,0);">用于监控Reader端和Writer端的数据同步性能</span></td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p></li>
<li>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">【Reader插件基本参数】</span></p>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">PluginReaderParameter是DataLink所有Reader插件的通用参数，具体类型的Reader插件可以自定义参数，但是必须继承PluginReaderParameter。</span></p>
<table class="wrapped"><colgroup><col /><col /><col /><col /></colgroup>
<tbody>
<tr>
<th><span style="color: rgb(0,0,0);">PluginReaderParameter参数</span></th>
<th><span style="color: rgb(0,0,0);">参数描述</span></th>
<th><span style="color: rgb(0,0,0);">默认值</span></th>
<th colspan="1"><span style="color: rgb(0,0,0);">备注</span></th></tr>
<tr>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">mediaSourceId</span></p></td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">Reader关联的数据源的id</span></p></td>
<td colspan="1"><span style="color: rgb(0,0,0);">无</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">冗余存储</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">dump</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">是否需要dump fetch到的数据</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">false</span></p></td>
<td colspan="1"><span style="color: rgb(0,0,0);">用于确认Reader端获取的Binlog数据，有助于排查问题</span></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">ddlSync</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">是否同步ddl操作</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">true</span></p></td>
<td colspan="1"><span style="color: rgb(0,0,0);">主要针对关系型数据库</span></td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p></li>
<li>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">【Writer插件基本参数】</span></p>
<p class="auto-cursor-target"><span style="color: rgb(0,0,0);">PluginWriterParameter是DataLink所有Writer插件的通用参数，具体类型的Writer插件可以自定义参数，但是必须继承PluginWriterParameter。</span></p>
<table class="wrapped"><colgroup><col /><col /><col /><col /></colgroup>
<tbody>
<tr>
<th><span style="color: rgb(0,0,0);">PluginWriterParameter参数</span></th>
<th><span style="color: rgb(0,0,0);">参数描述</span></th>
<th><span style="color: rgb(0,0,0);">默认值</span></th>
<th><span style="color: rgb(0,0,0);">备注</span></th></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">poolSize</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Writer的线程池大小</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">5</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">根据MediaMapping的配置情况设置一个合理的值</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">dryRun</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">dryRun==true时不会进行实际写入操作</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">false</span></p></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">useBatch</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">是否开启批量写入</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">true</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">不同的Writer对批量写入会有不同的定义</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">batchSize</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">批量写入时每个批次的大小</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">50</span></p></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">merging</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">是否可以对数据进行合并</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">false</span></p></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">maxRetryTimes</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">最大重试次数</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">3</span></p></td>
<td><br /></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">retryMode</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">重试模式</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">Always</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">当Task写入出现异常时，有四种处理方式：</span></p>
<p><span style="color: rgb(0,0,0);">Always,//一直重试<br />TimesOutDiscard,//超过重试次数后丢弃数据<br />TimesOutError,//超过重试次数后抛异常，终止任务<br />NoAndError;//不重试，直接抛异常,终止Task</span></p></td></tr>
<tr>
<td>
<p><span style="color: rgb(0,0,0);">syncAutoAddColumn</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">目标端缺少列时，是否自动加列</span></p></td>
<td>
<p><span style="color: rgb(0,0,0);">true</span></p></td>
<td><span style="color: rgb(0,0,0);">用于源端加字段时，在目标端自动补全相应字段</span></td></tr></tbody></table>
<p class="auto-cursor-target">注：<span style="color: rgb(0,0,0);">异常处理方式默认为一直重试，直到恢复成功为止，否则一直抛异常和报警。在</span><span style="color: rgb(0,0,0);">一直重试的情况下，</span><span style="color: rgb(0,0,0);">多数异常</span><span style="color: rgb(0,0,0);">可以自动恢复正常，如mysql到mysql的同步目标表缺字段</span><span style="color: rgb(0,0,0);">，或者</span><span style="color: rgb(0,0,0);">目标库因自身原因导致连接失败等问题，一些特殊异常需要</span><span style="color: rgb(0,0,0);">人工介入处理，比如暂不支持的</span><span style="color: rgb(0,0,0);">异构数据源之间的ddl同步</span><span style="color: rgb(0,0,0);">。</span></p></li></ul></div>
<div>
<div>
<p><span style="color: rgb(0,0,0);font-size: 16.0px;"><br /></span></p></div></div>