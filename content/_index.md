---
title: "Sanjeev Sethi"
linkTitle: "Home"
description: "Go systems engineer with a merged Cilium contribution and Kubernetes/Linux networking depth (CNI, Netlink, VXLAN, AF_PACKET, MPTCP)."
---

{{< blocks/cover title="Hey, I'm Sanjeev 👋" image_anchor="top" height="full" >}}
<p class="lead mt-4 mb-2">Go systems engineer with a merged Cilium contribution and Kubernetes/Linux networking depth (CNI, Netlink, VXLAN, AF_PACKET, MPTCP).</p>
<p class="fs-5 opacity-75 mb-4">B.Tech — NIT Karnataka, Surathkal</p>

<div class="d-flex flex-wrap justify-content-center gap-2 mb-4">
  <!-- Resume button hidden for now
  <div class="resume-pill-btn me-2 mb-2" role="group" aria-label="Résumé formats">
    <a class="resume-pill-main" href="/resume.pdf" target="_blank" rel="noopener" title="View PDF Résumé">
      <i class="fas fa-file-lines me-2"></i>Résumé
    </a>
    <span class="resume-pill-divider" aria-hidden="true"></span>
    <div class="resume-pill-formats">
      <a class="resume-pill-format format-pdf" href="/resume.pdf" target="_blank" rel="noopener" title="Open PDF version">
        <i class="fas fa-file-pdf"></i>
        <span>PDF</span>
      </a>
      <a class="resume-pill-format format-docx" href="/resume.docx" download="Sanjeev_Sethi_Resume.docx" title="Download Word (.docx) version">
        <i class="fas fa-file-word"></i>
        <span>DOCX</span>
      </a>
    </div>
  </div>
  -->
  <a class="btn btn-lg btn-primary me-2 mb-2" href="https://github.com/Sanjeevliv" target="_blank" rel="noopener">
    GitHub <i class="fab fa-github ms-1"></i>
  </a>
  <a class="btn btn-lg btn-info me-2 mb-2" href="https://linkedin.com/in/Sanjeevliv" target="_blank" rel="noopener">
    LinkedIn <i class="fab fa-linkedin ms-1"></i>
  </a>
  <a class="btn btn-lg btn-secondary me-2 mb-2" href="mailto:sanjeevsethilive@gmail.com">
    Email <i class="fas fa-envelope ms-1"></i>
  </a>
</div>

{{< blocks/link-down color="info" >}}
{{< /blocks/cover >}}

<div id="td-block-1" class="container my-5" style="max-width: 860px; scroll-margin-top: 80px;">

<div class="mb-5">
  <h2 class="mb-4 pb-2 border-bottom" style="border-color: var(--border-color) !important;">Experience &amp; Open-Source Engineering</h2>

  <div class="card p-4 mb-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <div class="d-flex justify-content-between align-items-start flex-wrap gap-2 mb-2">
      <div>
        <h3 class="h4 mb-1 fw-bold" style="color: var(--text-primary);">Cilium (CNCF Graduated Project)</h3>
        <p class="mb-0 small" style="color: var(--text-secondary);">Open-Source Contributor (Go Control Plane) &middot; Feb 2026 &middot; Upstream</p>
      </div>
      <a class="btn btn-sm btn-outline-primary" href="https://github.com/cilium/cilium/pull/44202" target="_blank" rel="noopener">
        Merged PR #44202 <i class="fas fa-code-merge ms-1"></i>
      </a>
    </div>
    <ul class="mt-2 mb-3 ps-3" style="color: var(--text-primary); line-height: 1.65;">
      <li class="mb-2">
        <strong>Control-plane migration:</strong> Migrated Cilium's <code>nodemap</code> <code>MapV2</code> Go interface and node-ID lifecycle paths (<code>pkg/maps/nodemap</code>, <code>pkg/datapath/linux</code>) from <code>net.IP</code> to value-type <code>netip.Addr</code> (<code>#24246</code>), replacing string-keyed test fakes with direct <code>map[netip.Addr]</code> lookups.
      </li>
      <li>
        <strong>BPF map key safety:</strong> Guarded against zero-value <code>netip.Addr</code> panics during BPF <code>NodeKey</code> serialization (<code>IsValid</code>/<code>As4</code>/<code>As16</code>) while preserving existing kernel map key layout across unit and privileged datapath test suites.
      </li>
    </ul>
    <div class="d-flex flex-wrap gap-2">
      <span class="badge bg-dark border text-light py-1 px-2">Go</span>
      <span class="badge bg-dark border text-light py-1 px-2">Cilium</span>
      <span class="badge bg-dark border text-light py-1 px-2">eBPF / BPF Maps</span>
      <span class="badge bg-dark border text-light py-1 px-2">Linux Datapath</span>
    </div>
  </div>

  <div class="card p-4 mb-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <div class="mb-2">
      <h3 class="h4 mb-1 fw-bold" style="color: var(--text-primary);">National Institute of Technology Karnataka, Surathkal</h3>
      <p class="mb-0 small" style="color: var(--text-secondary);">Independent Network Engineering Project (Advisor: Prof. Mohit Tahiliani) &middot; Jun 2025 &ndash; Dec 2025</p>
    </div>
    <ul class="mt-2 mb-3 ps-3" style="color: var(--text-primary); line-height: 1.65;">
      <li class="mb-2">
        <strong>Multi-WAN MPTCP:</strong> Eliminated single-ISP outages and asymmetric link reordering on campus edge gateways by engineering a multi-WAN link aggregation router on OpenWrt using Multipath TCP (MPTCP), bonding 2 physical uplinks into one logical socket.
      </li>
      <li>
        <strong>Throughput &amp; failover:</strong> Delivered 70&ndash;80% aggregate link utilization (~1.5x single-uplink throughput) under sustained multi-flow benchmarks via source policy routing; validated zero-reset subflow failover upon mid-transfer physical cable severance.
      </li>
    </ul>
    <div class="d-flex flex-wrap gap-2">
      <span class="badge bg-dark border text-light py-1 px-2">MPTCP</span>
      <span class="badge bg-dark border text-light py-1 px-2">OpenWrt</span>
      <span class="badge bg-dark border text-light py-1 px-2">Linux Routing</span>
      <span class="badge bg-dark border text-light py-1 px-2">TCP/IP</span>
    </div>
  </div>
</div>

<div class="mb-5">
  <h2 class="mb-4 pb-2 border-bottom" style="border-color: var(--border-color) !important;">Projects</h2>

  <div class="card p-4 mb-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <div class="d-flex justify-content-between align-items-start flex-wrap gap-2 mb-2">
      <div>
        <h3 class="h4 mb-1 fw-bold" style="color: var(--text-primary);">MyCNI &mdash; Kubernetes CNI Plugin</h3>
        <p class="mb-0 small" style="color: var(--text-secondary);">Oct 2026 &ndash; Present</p>
      </div>
      <a class="btn btn-sm btn-outline-primary" href="https://github.com/Sanjeevliv/mycni" target="_blank" rel="noopener">
        View on GitHub <i class="fab fa-github ms-1"></i>
      </a>
    </div>
    <ul class="mt-2 mb-3 ps-3" style="color: var(--text-primary); line-height: 1.65;">
      <li class="mb-2">
        <strong>CNI plugin &amp; IPAM:</strong> Architected a CNI v1.0-compliant container networking plugin and node DaemonSet in Go, automating pod network namespace isolation, veth pair provisioning, bridge attachment (<code>mycni0</code>), and <code>flock</code>-secured IPAM.
      </li>
      <li>
        <strong>VXLAN &amp; MTU:</strong> Engineered cross-node packet transport via direct L3 netlink routes and an L2-over-UDP VXLAN overlay; resolved a 1500B PMTUD blackhole by dynamically enforcing a 1450B pod MTU for 50-byte outer encapsulation.
      </li>
    </ul>
    <div class="d-flex flex-wrap gap-2">
      <span class="badge bg-dark border text-light py-1 px-2">Go</span>
      <span class="badge bg-dark border text-light py-1 px-2">Kubernetes</span>
      <span class="badge bg-dark border text-light py-1 px-2">CNI</span>
      <span class="badge bg-dark border text-light py-1 px-2">Linux Netlink</span>
      <span class="badge bg-dark border text-light py-1 px-2">VXLAN</span>
      <span class="badge bg-dark border text-light py-1 px-2">IPAM</span>
    </div>
  </div>

  <div class="card p-4 mb-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <div class="d-flex justify-content-between align-items-start flex-wrap gap-2 mb-2">
      <div>
        <h3 class="h4 mb-1 fw-bold" style="color: var(--text-primary);">FrameTap &mdash; Layer 2 Packet Sniffer</h3>
        <p class="mb-0 small" style="color: var(--text-secondary);">Aug 2026 &ndash; Present</p>
      </div>
      <a class="btn btn-sm btn-outline-primary" href="https://github.com/Sanjeevliv/frametap" target="_blank" rel="noopener">
        View on GitHub <i class="fab fa-github ms-1"></i>
      </a>
    </div>
    <ul class="mt-2 mb-3 ps-3" style="color: var(--text-primary); line-height: 1.65;">
      <li class="mb-2">
        <strong>Raw-socket capture:</strong> Engineered a zero-dependency Layer 2 packet sniffer in pure Go using raw syscalls via <code>AF_PACKET</code> and <code>SOCK_RAW</code>, parsing Ethernet frames, EtherType, IPv4 headers, and ARP packets without <code>cgo</code> or <code>libpcap</code>.
      </li>
      <li>
        <strong>Zero-allocation datapath:</strong> Eliminated garbage collection overhead in the packet capture loop by enforcing zero per-packet heap allocations, reusing pre-allocated ring buffers and slicing byte payloads in-place.
      </li>
    </ul>
    <div class="d-flex flex-wrap gap-2">
      <span class="badge bg-dark border text-light py-1 px-2">Go</span>
      <span class="badge bg-dark border text-light py-1 px-2">Linux</span>
      <span class="badge bg-dark border text-light py-1 px-2">AF_PACKET</span>
      <span class="badge bg-dark border text-light py-1 px-2">Syscalls</span>
      <span class="badge bg-dark border text-light py-1 px-2">TCP/IP</span>
      <span class="badge bg-dark border text-light py-1 px-2">Docker</span>
    </div>
  </div>
</div>

<div class="mb-5">
  <h2 class="mb-3 pb-2 border-bottom" style="border-color: var(--border-color) !important;">Technical Skills</h2>
  <div class="card p-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <ul class="list-unstyled mb-0" style="color: var(--text-primary); line-height: 1.85;">
      <li><strong>Languages:</strong> Go, Python, Bash</li>
      <li><strong>Cloud &amp; DevOps:</strong> Kubernetes, Docker, Terraform, Helm, CI/CD, GitHub Actions, GCP</li>
      <li><strong>Networking:</strong> TCP/IP, Raw Sockets (<code>AF_PACKET</code>), MPTCP, DNS, HTTP, IPv4/IPv6, VXLAN</li>
      <li><strong>Linux &amp; Tooling:</strong> Linux, Systemd, <code>tcpdump</code>, <code>iproute2</code>, <code>iptables</code>, <code>nftables</code></li>
      <li><strong>Observability &amp; Reliability:</strong> Prometheus, Grafana, SLIs/SLOs</li>
    </ul>
  </div>
</div>

<div class="mb-5">
  <h2 class="mb-3 pb-2 border-bottom" style="border-color: var(--border-color) !important;">About</h2>
  <div class="card p-4 border rounded-3" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
    <p class="fs-5 mb-0" style="color: var(--text-primary); line-height: 1.7;">
      I learn by building systems, debugging real problems, and understanding how things work underneath the abstractions. I'm particularly interested in Linux, networking, infrastructure, and distributed systems.
    </p>
  </div>
</div>

<div class="card p-4 border rounded-3 text-center mb-5" style="background-color: var(--bg-secondary); border-color: var(--border-color) !important;">
  <h3 class="h5 mb-3" style="color: var(--text-secondary);">Get in Touch</h3>
  <div class="d-flex justify-content-center flex-wrap gap-4">
    <a class="text-decoration-none fs-5" href="mailto:sanjeevsethilive@gmail.com">
      <i class="fas fa-envelope me-1"></i> sanjeevsethilive@gmail.com
    </a>
    <a class="text-decoration-none fs-5" href="https://github.com/Sanjeevliv" target="_blank" rel="noopener">
      <i class="fab fa-github me-1"></i> GitHub
    </a>
    <a class="text-decoration-none fs-5" href="https://linkedin.com/in/Sanjeevliv" target="_blank" rel="noopener">
      <i class="fab fa-linkedin me-1"></i> LinkedIn
    </a>
  </div>
</div>

</div>
