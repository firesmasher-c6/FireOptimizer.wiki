<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Freezing Machines</h1>
<p>Freezing stops a confirmed lag machine from running without destroying it. Unfreezing restores it exactly as it was.</p>
<h2>Commands</h2>
<ul>
<li><code>/fopt freeze &lt;id&gt;</code> and <code>/fopt unfreeze &lt;id&gt;</code></li>
<li><code>/fopt freezeall</code> and <code>/fopt unfreezeall</code></li>
<li><code>/fopt tp &lt;id&gt;</code> to go look at a machine</li>
<li><code>/fopt override &lt;id&gt;</code> to mark a false positive</li>
<li><code>/fopt history</code> to see recent removals</li>
</ul>
<p>The Machines page in the menu has the same actions as buttons.</p>
<h2>Settings (<code>freeze.*</code>)</h2>

Key | Default | Meaning
-- | -- | --
enabled | true | Master switch
auto-freeze | true | Freeze machines as soon as they are confirmed
persist | true | Save frozen machines to data/frozen.yml and restore them on restart
auto-unfreeze | false | Unfreeze automatically after a delay
auto-unfreeze-duration-seconds | 3600 | Delay for auto-unfreeze
analysis-radius | 4 | Radius used to group connected components
max-analysis-blocks | 512 | Upper bound on blocks analysed per machine
max-analysis-candidates-per-scan | 8 | Candidates analysed per scan
minimum-component-blocks | 10 | Smallest machine worth freezing


<p>Frozen machines survive <code>/fopt reload</code> and server restarts.</p>
<h2>Rollback</h2>
<p>With <code>rollback.enabled</code>, removals are written to <code>removal-history.dat</code> (up to <code>rollback.max-history</code> entries) so they can be reviewed and reversed.</p>
<h2>Protection</h2>
<p><code>removal-protection</code> lets you protect block types, regions and whole worlds from being frozen or removed, and <code>admin-bypass</code> lets players with the bypass permission through.</p></body></html><!--EndFragment-->
</body>
</html>