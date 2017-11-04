<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Reboot the OPNsense server.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Restart-OPNsense [-WhatIf] [-Confirm] [&lt;CommonParameters&gt;]

</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">The Restart-OPNsense cmdlet will reboot the OPNsense server. Use this command with care, as this will make your appliance inaccessible while it restarts.
<br />

<br />
In order to prevent accidental reboots, the command will request user confirmation before executing the command on the OPNsense server.
<br />
You must specify the -Confirm parameter if you want to reboot the server without user intervention.</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-WhatIf</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Confirm</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Ask user confirmation before restarting the OPN server.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>$true</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, InformationAction, InformationVariable,<br />
WarningAction, WarningVariable, OutBuffer, PipelineVariable and OutVariable.<br />
For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;"></p>
<p style="margin-left: 80px;"></p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"></p>
<p style="margin-left: 80px;"></p>
<h2><strong>Notes</strong></h2>
<h2><strong>Examples</strong></h2>
<h3>With user confirmation</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Restart-OPNsense</pre>
<h3>Without user confirmation</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Restart-OPNsense -Confirm:$false</pre>
<h2><strong>Related links</strong></h2>

