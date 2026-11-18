<html>
<body>
<!--StartFragment--><html><head></head><body><p>cheval is a consistent, verified APT repository mirror written in Rust, with a terminal UI, a daemon, offline bundles and a receiving side for data diodes. This page covers version 0.7.0.</p>
<h2>Installation</h2>
<p>Download the <code>.deb</code> for your architecture from the releases page and install it:</p>
<pre><code class="language-sh">sudo apt install ./cheval_0.7.0_amd64.deb     # dpkg --print-architecture tells you which
</code></pre>

Package | For
-- | --
cheval_<version>_amd64.deb | 64-bit x86 PCs and servers
cheval_<version>_arm64.deb | 64-bit ARM: Raspberry Pi 3/4/5 on a 64-bit OS, ARM servers
cheval_<version>_armhf.deb | 32-bit ARM: every Raspberry Pi on 32-bit Raspberry Pi OS (built for ARMv6 hard-float)


<p>Other ideas on the list: checking key expiry, refetching Release when an index changes mid-run, and feeding ingest status into the status stream. CentOS 7 and 8 are end-of-life and would be a one-time archive pull.</p>
<h3>Open questions</h3>
<ul>
<li>Which ports the diode passes for the status stream, and whether HMAC signing is required on the receiving side.</li>
<li>How the diode writes into the drop folder: temporary names, whether it keeps modification times, and whether files may be moved out of it.</li>
<li>The results of the first real run and of v0.7.0 verification.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>