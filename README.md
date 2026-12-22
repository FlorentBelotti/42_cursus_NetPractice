<div align="left">

### 42_cursus_NetPractice![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<div align="left">

![TCP/IP](https://img.shields.io/badge/TCP%2FIP-networking-0A66C2?style=for-the-badge)
![JSON](https://img.shields.io/badge/json-5E5C5C?style=for-the-badge&logo=json&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ul>
</nav>

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The NetPractice project is a practical introduction to networking. There is no code to write: the work consists of configuring small networks in a web interface provided by 42, level after level, until every machine can reach the ones it is supposed to reach. This project helps in understanding TCP/IP addressing, subnet masks, and routing.

</div>
</section>

<div align="left">

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The project is done in the training interface provided with the subject, opened locally in a web browser.</li>
    <li>Each level shows a network diagram and a list of goals. Only some fields can be edited: IP addresses, subnet masks, and routes.</li>
    <li>A level is solved when all its goals pass. Its configuration can then be exported as a file.</li>
    <li>The configuration files of the 10 levels must be turned in at the root of the Git repository.</li>
    <li>During the evaluation, new levels have to be solved live, so the concepts must be understood, not only the submitted answers.</li>
</ul>
</section>
</div>

<div align="left">

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<p>To solve the 10 levels, you must be able to:</p>
<ul>
    <li>Give each interface an IP address that belongs to the right network.</li>
    <li>Choose subnet masks, in dotted notation (<code>255.255.255.192</code>) or CIDR notation (<code>/26</code>), and compute the range of addresses they allow.</li>
    <li>Split an address range into subnets that do not overlap.</li>
    <li>Tell private address ranges (such as <code>10.0.0.0/8</code> or <code>192.168.0.0/16</code>) from public ones, which are the only ones reachable from the Internet.</li>
    <li>Understand the role of switches and routers in a network.</li>
    <li>Write routes, including default routes (<code>default</code> or <code>0.0.0.0/0</code>), and set the gateway each machine or router must use.</li>
</ul>
</section>
</div>

<div align="left">

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<p>The repository contains the 10 exported configurations, <code>level1.json</code> to <code>level10.json</code>. Each file holds two objects:</p>
<ul>
    <li><code>ifs</code>: the interfaces, named after their machine and their number (<code>A1</code> is the first interface of host A, <code>R12</code> the second interface of router R1). Each one stores the <code>ip</code> and <code>mask</code> fields set during the level.</li>
    <li><code>routes</code>: the routes, named the same way (<code>Ar1</code> is the first route of host A, <code>Ir1</code> a route on the Internet side). Each one stores its destination in <code>route</code> and its next hop in <code>gate</code>.</li>
</ul>
<p>Only the editable fields appear, so an empty object means nothing had to be set on that interface or route.</p>

<h3>Levels</h3>
<ul>
    <li><code>level1.json</code> and <code>level2.json</code>: IP addresses and masks between hosts directly connected, without any route.</li>
    <li><code>level3.json</code>: three hosts behind a switch, on the same subnet.</li>
    <li><code>level4.json</code>: hosts, a switch, and a router with three interfaces.</li>
    <li><code>level5.json</code>: the first routes, with a gateway set on each host.</li>
    <li><code>level6.json</code>: a network connected to the Internet, with a route on the Internet side.</li>
    <li><code>level7.json</code>: two routers in a chain, each with its own default route.</li>
    <li><code>level8.json</code> to <code>level10.json</code>: hosts, two routers, and the Internet, with subnets of different sizes down to <code>/30</code> point-to-point links.</li>
</ul>
</section>
</div>

<div align="left">

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<p>NetPractice is a short project compared with the rest of the common core, but it is the first one about networking, before ft_irc (or webserv, the other project offered at the same stage). Solving the levels by hand is a way to learn how addresses, masks, and routes fit together.</p>
</section>
</div>

</div>
</div>
