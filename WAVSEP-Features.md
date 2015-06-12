<p><h3>Project WAVSEP currently includes the following test cases:</h3> 
<u>Vulnerabilities:</u> 
<ul> 
<li><b>Path Traversal/LFI:</b> 816 test cases, implemented in 816 jsp pages (GET & POST)</li>
<li><b>Remote File Inclusion (XSS via RFI):</b> 108 test cases, implemented in 108 jsp pages (GET & POST)</li>
<li><b>Reflected XSS:</b> 66  test cases, implemented in 64 jsp pages (GET & POST)</li>
<li><b>Error Based SQL Injection:</b> 80  test cases, implemented in 76 jsp pages (GET & POST)</li>
<li><b>Blind SQL Injection:</b> 46  test cases, implemented in 44 jsp pages (GET & POST)</li>
<li><b>Time Based SQL Injection:</b> 10  test cases, implemented in 10 jsp pages (GET & POST)</li>
<li><b>Unvalidated Redirect:</b> 60  test cases, implemented in 60 jsp pages (GET & POST)</li>
<li><b>Old, Backup and Unreferenced Files:</b> 184 test cases, implemented in 184 files (GET Only)</li>
<li><b>Passive Information Disclosure/Session Vulnerabilities (inspired/imported from ZAP-WAVE):</b> 3 test cases of erroneous information leakage, and 2 cases of improper authentication / information disclosure - implemented in 5 jsp pages</li>
<li><b>Experimental Test Cases (inspired/imported from ZAP-WAVE):</b> 9 additional RXSS test cases (anticsrf tokens, secret input vectors, tag signatures, etc), and 2 additional SQLi test cases (INSERT) - implemented in 11 jsp pages (GET &amp; POST)</li>
</ul>
</p>
<p>
<u>False Positives: </u>
<ul>
<li>7 different categories of false positive Reflected XSS vulnerabilities (GET & POST)</li>
<li>10 different categories of false positive SQL Injection vulnerabilities (GET & POST)</li>
<li>8 different categories of false positive path traversal/LFI vulnerabilities (GET & POST)</li>
<li>6 different categories of false positive (xss via) remote file inclusion vulnerabilities (GET & POST)</li>
<li>9 different categories of false positive unvalidated redirect vulnerabilities (GET & POST)</li>
<li>3 different behavior categories of false positive old, backup and unreferenced files (GET Only)</li>
</ul>
</p>
<p>
<u>Additional Features: </u>
<ul>
<li> A simple web interface for accessing the vulnerable pages </li>
<li> An auto-installer for the mysql database schema (/wavsep-install/install.jsp) </li>
<li> Sample detection &amp; exploitation payloads for each and every test case </li>
<li> Database connection pool support, ensuring the consistency of scanning results </li>
</ul>
</p>

<p>
<h3>Usage</h3> Although some of the test cases are vulnerable to additional exposures, the purpose of each test case is to evaluate the detection accuracy of one type of exposure, and thus, “out of scope” exposures should be ignored when evaluating the accuracy of vulnerability scanners.
</p>