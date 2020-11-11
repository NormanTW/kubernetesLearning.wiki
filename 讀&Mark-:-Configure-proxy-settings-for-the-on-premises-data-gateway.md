						<ul class="metadata page-metadata" data-bi-name="page info" lang="en-us" dir="ltr">
							<li>
								<time class="" data-article-date="" aria-label="Article review date" datetime="2019-07-15T00:00:00.000Z" data-article-date-source="ms.date">07/15/2019</time>
							</li>
									<li class="readingTime">3 minutes to read</li>
								<li class="contributors-holder">
										<a href="https://github.com/MicrosoftDocs/data-integration/blob/master/data-integration/gateway/service-gateway-proxy.md" title="6 Contributors" aria-label="6 Contributors">
									<ul class="contributors" data-bi-name="contributors" aria-hidden="true">
												<li><img src="https://github.com/arthiriyer.png?size=32" data-src="https://github.com/arthiriyer.png?size=32" role="presentation"></li>
												<li><img src="https://github.com/KumarVivek.png?size=32" data-src="https://github.com/KumarVivek.png?size=32" role="presentation"></li>
												<li><img src="https://github.com/DougKlopfenstein.png?size=32" data-src="https://github.com/DougKlopfenstein.png?size=32" role="presentation"></li>
												<li><img src="https://github.com/mgblythe.png?size=32" data-src="https://github.com/mgblythe.png?size=32" role="presentation"></li>
												<li><img src="https://github.com/paulth1.png?size=32" data-src="https://github.com/paulth1.png?size=32" role="presentation"></li>
										<li><span class="is-size-extra-small has-text-subtle">+1</span></li>
									</ul>
										</a>
								</li>
						</ul>

						<nav id="center-doc-outline" class="doc-outline is-hidden-desktop" data-bi-name="intopic toc" role="navigation" aria-label="Article Outline">
							<h3>In this article</h3>
						<ol><li><a href="#configure-proxy-settings">Configure proxy settings</a></li><li><a href="#change-the-gateway-service-account-to-a-domain-user">Change the gateway service account to a domain user</a></li><li><a href="#next-steps">Next steps</a></li></ol></nav>

						<!-- <content> -->
							<p>Your work environment might require that you go through a proxy to access the internet. This could prevent the Microsoft on-premises data gateway from connecting to the service.</p>
<p>The following post on superuser.com discusses how you can try to determine if you have a proxy on your network:
<a href="https://superuser.com/questions/346372/how-do-i-know-what-proxy-server-im-using" data-linktype="external">How do I know what proxy server I'm using? (SuperUser.com)</a>.</p>
<p>Although most gateway configuration settings can be changed by using the on-premises data gateway app, proxy information is configured within a .NET configuration file. The location and file names are different, depending on the gateway you're using.</p>
<p>Two main configuration files are involved with the gateway in which proxy settings can be edited:</p>
<ul>
<li>The first file is for the configuration screens that actually configure the gateway. If you're having issues configuring the gateway, look at the following file: <em>C:\Program Files\On-premises data gateway\enterprisegatewayconfigurator.exe.config</em>.</li>
<li>The second file is for the actual Windows service that interacts with the cloud service using the gateway. This file handles the requests: <em>C:\Program Files\On-premises data gateway\Microsoft.PowerBI.EnterpriseGateway.exe.config</em>.</li>
</ul>
<p>If you're going to make changes to the proxy configuration, these files must be edited so that proxy configurations are exactly the same in both files.</p>
<h2 id="configure-proxy-settings" class="heading-anchor"><a class="anchor-link docon docon-link" href="#configure-proxy-settings" aria-labelledby="configure-proxy-settings"></a>Configure proxy settings</h2>
<p>The following sample shows the default proxy configuration found in both of the two main configuration files.</p>
<div class="codeHeader" id="code-try-0" data-bi-name="code-header"><span class="language">XML</span><button type="button" class="action is-relative" data-bi-name="copy" aria-label="Copy code">
				<span class="icon">
					<span class="docon docon-edit-copy" role="presentation"></span>
				</span>
				<span>Copy</span>
				<div class="successful-copy-alert is-absolute has-right-zero has-top-zero has-left-zero has-bottom-zero is-flex has-flex-align-items-center has-flex-justify-content-center has-text-success-invert has-background-success is-transparent" aria-hidden="true">
					<span class="icon is-size-large">
						<span class="docon docon-check-mark" role="presentation"></span>
					</span>
				</div>
			</button></div><pre tabindex="0" class="has-inner-focus"><code class="lang-xml" data-author-content="<system.net>
    <defaultProxy useDefaultCredentials=&quot;true&quot; />
</system.net>
"><span><span class="hljs-tag">&lt;<span class="hljs-name">system.net</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">defaultProxy</span> <span class="hljs-attr">useDefaultCredentials</span>=<span class="hljs-string">"true"</span> /&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-name">system.net</span>&gt;</span>
</span></code></pre>
<p>The default configuration works with Windows authentication. If your proxy uses another form of authentication, you must change the settings. If you aren't sure, contact your network administrator.</p>
<p>We don't recommend basic proxy authentication. Using basic proxy authentication might cause proxy authentication errors that result in the gateway not being properly configured. Use a stronger proxy authentication mechanism to resolve.</p>
<p>In addition to using default credentials, you can add a <code>&lt;proxy&gt;</code> element to define proxy server settings in more detail. For example, you can specify that your on-premises data gateway should always use the proxy, even for local resources, by setting the <em>bypassonlocal</em> parameter to false. This can help in troubleshooting situations, if you want to track all HTTPS requests that originate from a gateway in the proxy log files. The following sample configuration specifies that all requests must go through a specific proxy with the IP address 192.168.1.10.</p>
<div class="codeHeader" id="code-try-1" data-bi-name="code-header"><span class="language">XML</span><button type="button" class="action is-relative" data-bi-name="copy" aria-label="Copy code">
				<span class="icon">
					<span class="docon docon-edit-copy" role="presentation"></span>
				</span>
				<span>Copy</span>
				<div class="successful-copy-alert is-absolute has-right-zero has-top-zero has-left-zero has-bottom-zero is-flex has-flex-align-items-center has-flex-justify-content-center has-text-success-invert has-background-success is-transparent" aria-hidden="true">
					<span class="icon is-size-large">
						<span class="docon docon-check-mark" role="presentation"></span>
					</span>
				</div>
			</button></div><pre tabindex="0" class="has-inner-focus"><code class="lang-xml" data-author-content="<system.net>
    <defaultProxy useDefaultCredentials=&quot;true&quot;>
        <proxy  
            autoDetect=&quot;false&quot;  
            proxyaddress=&quot;http://192.168.1.10:3128&quot;  
            bypassonlocal=&quot;false&quot;  
            usesystemdefault=&quot;true&quot;
        />  
    </defaultProxy>
</system.net>
"><span><span class="hljs-tag">&lt;<span class="hljs-name">system.net</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">defaultProxy</span> <span class="hljs-attr">useDefaultCredentials</span>=<span class="hljs-string">"true"</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">proxy</span>  
            <span class="hljs-attr">autoDetect</span>=<span class="hljs-string">"false"</span>  
            <span class="hljs-attr">proxyaddress</span>=<span class="hljs-string">"http://192.168.1.10:3128"</span>  
            <span class="hljs-attr">bypassonlocal</span>=<span class="hljs-string">"false"</span>  
            <span class="hljs-attr">usesystemdefault</span>=<span class="hljs-string">"true"</span>
        /&gt;</span>  
    <span class="hljs-tag">&lt;/<span class="hljs-name">defaultProxy</span>&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-name">system.net</span>&gt;</span>
</span></code></pre>
<p>Additionally, for the gateway to connect to cloud data sources through a proxy, update one of the following files:</p>
<ul>
<li>On-premises data gateway up to and including March 2020 release—<em>C:\Program Files\On-premises data gateway\Microsoft.Mashup.Container.NetFX45.exe.config</em>.</li>
<li>On-premises data gateway April 2020 and newer—<em>C:\Program Files\On-premises data gateway\m\Microsoft.Mashup.Container.NetFX45.exe.config</em>.</li>
</ul>
<p>In the file, expand the <code>&lt;configurations&gt;</code> section to include the following contents, and update the <code>proxyaddress</code> attribute with your proxy information. The following example routes all cloud requests through a specific proxy with the IP address 192.168.1.10.</p>
<div class="codeHeader" id="code-try-2" data-bi-name="code-header"><span class="language">XML</span><button type="button" class="action is-relative" data-bi-name="copy" aria-label="Copy code">
				<span class="icon">
					<span class="docon docon-edit-copy" role="presentation"></span>
				</span>
				<span>Copy</span>
				<div class="successful-copy-alert is-absolute has-right-zero has-top-zero has-left-zero has-bottom-zero is-flex has-flex-align-items-center has-flex-justify-content-center has-text-success-invert has-background-success is-transparent" aria-hidden="true">
					<span class="icon is-size-large">
						<span class="docon docon-check-mark" role="presentation"></span>
					</span>
				</div>
			</button></div><pre tabindex="0" class="has-inner-focus"><code class="lang-xml" data-author-content="<configuration>
    <system.net>
        <defaultProxy useDefaultCredentials=&quot;true&quot; enabled=&quot;true&quot;>
        <proxy proxyaddress=&quot;http://192.168.1.10:3128&quot; bypassonlocal=&quot;true&quot; />
        </defaultProxy>
    </system.net>
</configuration>
"><span><span class="hljs-tag">&lt;<span class="hljs-name">configuration</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">system.net</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">defaultProxy</span> <span class="hljs-attr">useDefaultCredentials</span>=<span class="hljs-string">"true"</span> <span class="hljs-attr">enabled</span>=<span class="hljs-string">"true"</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">proxy</span> <span class="hljs-attr">proxyaddress</span>=<span class="hljs-string">"http://192.168.1.10:3128"</span> <span class="hljs-attr">bypassonlocal</span>=<span class="hljs-string">"true"</span> /&gt;</span>
        <span class="hljs-tag">&lt;/<span class="hljs-name">defaultProxy</span>&gt;</span>
    <span class="hljs-tag">&lt;/<span class="hljs-name">system.net</span>&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-name">configuration</span>&gt;</span>
</span></code></pre>
<p>To learn more about the configuration of the proxy elements for .NET configuration files, see <a href="https://msdn.microsoft.com/library/kd3cf2ex.aspx" data-linktype="external">defaultProxy Element (Network settings)</a>.</p>
<h2 id="change-the-gateway-service-account-to-a-domain-user" class="heading-anchor"><a class="anchor-link docon docon-link" href="#change-the-gateway-service-account-to-a-domain-user" aria-labelledby="change-the-gateway-service-account-to-a-domain-user"></a>Change the gateway service account to a domain user</h2>
<p>As explained earlier, when you configure the proxy settings to use default credentials, you might encounter authentication issues with your proxy. This situation is because the default service account is the Service SID, and not an authenticated domain user. You can change the service account of the gateway to allow proper authentication with your proxy. For more information about how to change the gateway service account, see <a href="service-gateway-service-account" data-linktype="relative-path">Change the on-premises data gateway service account</a>.</p>
<div class="alert is-info">
<p class="alert-title"><span class="docon docon-status-error-outline" aria-hidden="true"></span> Note</p>
<p>We recommend that you use a managed service account to avoid having to reset passwords. Learn how to create a <a href="https://technet.microsoft.com/library/dd548356.aspx" data-linktype="external">managed service account</a> within Active Directory.</p>
</div>
<h2 id="next-steps" class="heading-anchor"><a class="anchor-link docon docon-link" href="#next-steps" aria-labelledby="next-steps"></a>Next steps</h2>
<ul>
<li><a href="service-gateway-tshoot#firewall-or-proxy" data-linktype="relative-path">Firewall information</a></li>
</ul>

