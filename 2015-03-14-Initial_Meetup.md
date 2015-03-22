<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Overview</a>
<ul>
<li><a href="#sec-1-1">1.1. Features</a>
<ul>
<li><a href="#sec-1-1-1">1.1.1. Must</a></li>
<li><a href="#sec-1-1-2">1.1.2. Should</a></li>
<li><a href="#sec-1-1-3">1.1.3. Could</a></li>
</ul>
</li>
<li><a href="#sec-1-2">1.2. People</a></li>
</ul>
</li>
<li><a href="#sec-2">2. Minimum Viable Product</a>
<ul>
<li><a href="#sec-2-1">2.1. Components</a></li>
<li><a href="#sec-2-2">2.2. Deployment</a></li>
</ul>
</li>
<li><a href="#sec-3">3. Future</a>
<ul>
<li><a href="#sec-3-1">3.1. Feature wishlist</a>
<ul>
<li><a href="#sec-3-1-1">3.1.1. Apps</a></li>
<li><a href="#sec-3-1-2">3.1.2. Language-flavored distros</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#sec-4">4. Meetings</a>
<ul>
<li><a href="#sec-4-1">4.1. <span class="todo TODO">TODO</span> Initial meetup</a>
<ul>
<li><a href="#sec-4-1-1">4.1.1. notes</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>

# Overview<a id="sec-1" name="sec-1"></a>

-   Title: Subrosa

## Features<a id="sec-1-1" name="sec-1-1"></a>

### Must<a id="sec-1-1-1" name="sec-1-1-1"></a>

-   secure
-   encrypted
    -   disk
    -   swap
-   easy to install
-   easy to maintain
-   mobile
-   documented
-   tested / dogfooded
-   open source

### Should<a id="sec-1-1-2" name="sec-1-1-2"></a>

-   minimize language / installation dependencies
-   multiple image installation paths
-   Zero Knowledge Privacy (ZKP)
-   **NOT reinvent wheels**
-   Single Signon to all components
-   Automated cert handling

### Could<a id="sec-1-1-3" name="sec-1-1-3"></a>

-   modular features

## People<a id="sec-1-2" name="sec-1-2"></a>

-   @ryankanno
-   @sthapa
-   @talexand
-   @mckaydavis
-   @nh
-   @wangbus

# Minimum Viable Product<a id="sec-2" name="sec-2"></a>

## Components<a id="sec-2-1" name="sec-2-1"></a>

-   OS
    Debian
-   Nginx
-   SSL
    -   libs
    -   server
-   GoogleApps surrogates
    -   Calendar
    -   Contacts
    -   Drive
        -   syncthing?
        -   OwnCloud?
    -   Mail server
        -   +webmail
-   Service-wide aggregator/dashboard/control center

## Deployment<a id="sec-2-2" name="sec-2-2"></a>

-   Ansible (+ playbooks)
    -   Setup local, push to host
-   Verifiable build process

# Future<a id="sec-3" name="sec-3"></a>

## Feature wishlist<a id="sec-3-1" name="sec-3-1"></a>

### Apps<a id="sec-3-1-1" name="sec-3-1-1"></a>

-   "What Mom uses"
-   Build your own AMI (amazon machine image)
-   Photo viewing
-   Video serving
-   OpenVPN
-   Git
    -   gitolite?
    -   gitlab?
-   Web journaling
    -   Wallabag?
-   Wiki/Collaborative editors/office shenanigans
-   Encryption/login handler?
    -   reboots etc.
-   Bloggin
-   VoIP
-   Autobackups
    -   Tarsnap?
-   2-Factor PAM

### Language-flavored distros<a id="sec-3-1-2" name="sec-3-1-2"></a>