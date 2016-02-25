<div dir="ltr" style="text-align: left;" trbidi="on">
<h2>
An Implementation of FSM framework using Spring and Java annotations</h2>
State machines are immensely useful and powerful pattern, yet the most neglected one. Over the years, I've used state machines in some form or the other, but the real need came when I had to design an Order Management System for an eCommerce platform at Symantec. It's difficult to appreciate the need for this pattern at the beginning, unless you have the experience of working on a similar system that did not use one, because the engineers did not foresee the need early on.<br />
<br />
There are few open source implementations of state machines, but none really matched our software stack with Spring and Java. Some of the other BPM frameworks that are there were too heavy weight for our purpose. So, I decided to write one that fit our need and easy to maintain as we had many engineers that were familiar with Spring.<br />
<br />
Before I delve into the details of implementation, I would like talk about some of the considerations that went into choosing a state machine framework over a conventional workflow approach.<br />
<br />
An entity like order can be in several different states during its life cycle. The state of an object encompasses data, behavior and events that an order can accept while in that state.<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
</div>
<div class="separator" style="clear: both; text-align: center;">
<a href="http://2.bp.blogspot.com/-Of4Xo9ZZIPw/Vp0TcbffZOI/AAAAAAAAAmA/CpgzHFJTk58/s1600/orderstates.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="158" src="http://2.bp.blogspot.com/-Of4Xo9ZZIPw/Vp0TcbffZOI/AAAAAAAAAmA/CpgzHFJTk58/s400/orderstates.png" width="400" /></a></div>
<a href="https://www.blogger.com/blogger.g?blogID=168944303074085817" imageanchor="1" style="clear: right; float: right; margin-bottom: 1em; margin-left: 1em;"></a><br />
<br />
<br />
Fig -1 above shows a <b>state model</b> ( graph of connected states) capturing some of the <b>states</b> in order management system. The blue line between the states indicate<b>&nbsp;transitions</b>, and each of the transition have&nbsp;<b>guard&nbsp;conditions&nbsp;</b>that need to be evaluated to true for the transition to take place.<br />
<br />
Every state of the order is derived from several transaction status flags. The events or messages an order can accept is determined by the state an order is at the time of the event . For instance, an order can be refunded only if it was settled. An order can only be settled if it was fulfilled. Some orders can be back-ordered and depends on inventory being available to fulfill. At every step along the way, we have several transaction statues to consider and several events that can happen. A combination of all these determine the state of an order. So, it becomes important to capture&nbsp; 'State' as a separate entity and a state machine allows us to automate the state flow. <br />
<br />
If we were to solve this using a traditional workflow approach, for every external request, we have to determine if the event can be processed in the first place by verifying the state of the order. If it can be&nbsp; processed, the method handling the event needs to determine the subsequent state of the order based on the status flags. If we introduce a new status later, every event handler would have to change to accommodate the new state. Status flags and checks will get scattered throughout the code making it hard to maintain.<br />
<br />
State machine also makes it easy to visualize the problem in terms of a state graph and allows us to translate the model in our mind to code through states, transitions and guard conditions.<br />
<br />
<h3 style="text-align: left;">
Components of FSM (Finite State Machine) framework&nbsp;</h3>
The core components of the FSM framework are the state engine and the framework base classes. The framework base classes provide an abstraction to define state, transitions, state model, and state aware Instance. The following class diagram describes the entities and shows the relationship between them.<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="http://3.bp.blogspot.com/-0t4hHI7aEwk/VqGuKrtOOJI/AAAAAAAAAmQ/CFk-MAPl7Qk/s1600/order%2Bmanagement.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="474" src="http://3.bp.blogspot.com/-0t4hHI7aEwk/VqGuKrtOOJI/AAAAAAAAAmQ/CFk-MAPl7Qk/s640/order%2Bmanagement.png" width="640" /></a></div>
<br />
<br />
The state engine uses the provided state model ( graph ) and runs a state aware entity like Order through the graph.<br />
<br />
The concrete state classes like 'New Order', 'Authorization Pending' implements the State interface. The methods of these state classes are annotated with the event code they handle. When an external event is received, the specific method of the state that handles the event is invoked. Every state class has a default method that gets invoked if no specific event handler is configured.<br />
<br />
Transitions are configured in spring xml files.&nbsp; A transition object has a source and a destination state and a list of guard conditions. Guard conditions are themselves objects that are configured as Spring beans with a single execute method that returns a boolean.<br />
<br />
A state model comprises of States and Transitions.<br />
<br />
Any object that needs state management like order needs to inherit from StateAware interface. The StateAware interface supplements the order with state history and details. The engine uses the information in the state aware order to flow it through the state model. <br />
<br />

The state model and transitions are defined as spring beans. A sample spring xml file 'spring-config-framework.xml' is provided as a part of test case. The XML can be easily converted to spring java based configuration as well.<br/>
<br />

In conclusion, state machines are really useful pattern when we have several statuses to manage. It keeps the code clean and is also easy to maintain. 
<div class="separator" style="clear: both; text-align: center;">
<br /></div>
<div class="separator" style="clear: both; text-align: center;">
<br /></div>
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<h2>
</h2>
</div>
