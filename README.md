Download Link: https://assignmentchef.com/product/SOLVED-ECE-GY-6403-Fundament

<p></p>
<p>
	<b><span>ECE </span></b><b><span>- </span></b><b><span>GY </span></b><b><span>6403 </span></b><b><span>Fundamentals </span></b><b><span>of </span></b><b><span>Analog </span></b><b><span>Integrated </span></b><b><span>Circuit </span></b><b><span>Design - </span></b><b><span>Fall 2025</span></b> 
</p>
<p>
	<b><span>Final</span></b><b> </b><b><span>Project</span></b> 
</p>
<p>
	<b><span>Design of a folded-c</span></b><b><span>ascode OTA</span></b> 
</p>

	<p>
		The objective of this&nbsp;final project is to design a folded-cascode operational&nbsp;transconductance amplifier (OTA). The OTA should satisfy the following specifications:
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;Gain&nbsp;&gt; 70&nbsp;dB
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;w3dB&nbsp;&gt; 20&nbsp;kHz
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Slew&nbsp;Rate&nbsp;&gt;&nbsp;30 V/μs
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;&nbsp;Phase&nbsp;Margin &gt;&nbsp;60。
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Power&nbsp;consumption&nbsp;&lt; 100 μW
	</p>
	<p>
		The cascode configuration is needed for achieving 70 dB gain in a single-stage&nbsp;differential amplifier.&nbsp;Please use the&nbsp;parameters&nbsp;below&nbsp;in your design.
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;VDD&nbsp;=&nbsp;1.2 V
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;CL &nbsp;= 2&nbsp;pF
	</p>
	<p align="justify">
		<b>Hint:</b><b> </b>You&nbsp;can&nbsp;use&nbsp;the&nbsp;schematic&nbsp;in&nbsp;Razavi’s&nbsp;book,&nbsp;Fig.&nbsp;9.18,&nbsp;or from&nbsp;your&nbsp;class&nbsp;notes.&nbsp;Note that the output should&nbsp;be single-ended.&nbsp;To&nbsp;achieve&nbsp;sufficient&nbsp;gain&nbsp;of the&nbsp;OTA,&nbsp;you&nbsp;need&nbsp;to&nbsp;choose&nbsp;the&nbsp;width&nbsp;and&nbsp;length&nbsp;of&nbsp;each&nbsp;transistor&nbsp;carefully.&nbsp;There&nbsp;are&nbsp;various&nbsp;methods that&nbsp;can&nbsp;be&nbsp;used to size&nbsp;the transistors&nbsp;properly. A&nbsp;common&nbsp;design&nbsp;procedure&nbsp;begins with&nbsp;rough&nbsp;hand calculation to estimate the sizing&nbsp;of each&nbsp;transistor&nbsp;as&nbsp;a&nbsp;starting&nbsp;point. &nbsp;The following steps will elaborate on&nbsp;the sizing by iteration, helped&nbsp;&nbsp;by&nbsp;the&nbsp;simulation&nbsp;results.
	</p>
	<p align="justify">
		<b>Hint:</b><b> </b>Design&nbsp;the&nbsp;OTA&nbsp;first,&nbsp;using&nbsp;a&nbsp;DC&nbsp;voltage&nbsp;supply&nbsp;in&nbsp;your&nbsp;simulation&nbsp;for&nbsp;the&nbsp;bias.&nbsp;Once&nbsp;all&nbsp;the&nbsp;requirements&nbsp;for&nbsp;the&nbsp;OTA&nbsp;are&nbsp;met,&nbsp;you&nbsp;can&nbsp;proceed&nbsp;to&nbsp;design&nbsp;the&nbsp;voltage&nbsp;biasing circuit.
	</p>

<p>
	<b>Project</b><b> </b><b>Report</b> 
</p>
<p>
	Your project report should include the following results:
</p>
<p>
	•&nbsp;&nbsp;&nbsp;Circuit design
</p>
<p>
	o&nbsp;In&nbsp;this&nbsp;part, you&nbsp;should&nbsp;explain&nbsp;how you&nbsp;used the&nbsp;design&nbsp;specifications to&nbsp;do <b>hand</b><b> </b><b>calculations</b><b> </b><b>for</b><b> </b><b>sizing</b><b> </b><b>each</b><b> </b><b>transistor</b>.&nbsp;This&nbsp;will&nbsp;serve&nbsp;as&nbsp;the&nbsp;starting point for the subsequent simulations.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;Simulation results
</p>
<p>
	o&nbsp;Sizing.&nbsp;In&nbsp;this&nbsp;section,&nbsp;you&nbsp;should&nbsp;provide&nbsp;an&nbsp;overall&nbsp;description&nbsp;of&nbsp;how&nbsp;the OTA&nbsp;operates.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;After your&nbsp;hand&nbsp;calculations and what&nbsp;modifications&nbsp;(and why) you&nbsp;did&nbsp;to&nbsp;satisfy&nbsp;all the design requirements. You should also&nbsp;include&nbsp;in this part the&nbsp;design&nbsp;of the&nbsp;voltage&nbsp;biasing&nbsp;circuit.&nbsp;The&nbsp;biasing&nbsp;circuit&nbsp;can&nbsp;be&nbsp;as&nbsp;simple&nbsp;as&nbsp;a&nbsp;current&nbsp;mirror&nbsp;for this&nbsp;part. At the end of this section,&nbsp;please&nbsp;include a table with&nbsp;the&nbsp;sizes&nbsp;of all&nbsp;your transistors.
</p>
<p>
	o&nbsp;AC simulations: In this part, you will present the results of your AC&nbsp;simulation. Your focus should be on showing the OTA gain, w3dB, and phase&nbsp;margin.
</p>
<p>
	o&nbsp;Slew&nbsp;rate:&nbsp;In&nbsp;this&nbsp;part,&nbsp;you&nbsp;will&nbsp;have&nbsp;to&nbsp;present&nbsp;how&nbsp;you&nbsp;tested&nbsp;the&nbsp;slew rate&nbsp;of your&nbsp;OTA.
</p>
<p>
	o&nbsp;Power&nbsp;consumption:&nbsp;In&nbsp;this&nbsp;part,&nbsp;you&nbsp;will&nbsp;use&nbsp;DC&nbsp;analysis&nbsp;to&nbsp;evaluate&nbsp;the power consumption of your&nbsp;design.
</p>
<p>
	o&nbsp;Noise:&nbsp;In this&nbsp;part, you should calculate the&nbsp;input-referred noise&nbsp;voltage&nbsp;of&nbsp;your design.
</p>
<p>
	o&nbsp;Transient simulation:&nbsp;In this part, you should show a transient&nbsp;simulation&nbsp;result that demonstrates the&nbsp;low-frequency gain of 70 dB.
</p>
<p>
	o&nbsp;(20%&nbsp;Bonus)&nbsp;Layout:&nbsp;In&nbsp;this&nbsp;part,&nbsp;provide&nbsp;the&nbsp;LVS&nbsp;and&nbsp;DRC&nbsp;results&nbsp;of&nbsp;your circuit. (The tutorial for this part&nbsp;is provided&nbsp;on&nbsp;the&nbsp;course’s&nbsp;page.)
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com