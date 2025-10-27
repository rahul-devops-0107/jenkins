# Jenkins Git Checkout DNS Issue Troubleshooting Summary

## Errors Encountered

1. Jenkins Git plugin error when trying to access GitHub repository:

hudson.plugins.git.GitException: Command "git ls-remote -h -- https://github.com/rahul-devops-0107/Shared-Libraries.git" returned status code 128:
stderr: fatal: unable to access 'https://github.com/rahul-devops-0107/Shared-Libraries.git/': Could not resolve host: github.com

- Cause: DNS resolution failure inside Jenkins environment.

2. Unable to run `sudo` commands as Jenkins user:

- Reason: Jenkins user does not have sudo permissions or password unknown.

---

## Troubleshooting Steps Performed

### Step 1: Verified Jenkins process and user

- Checked Jenkins process with:
```bash
ps aux | grep jenkins
Confirmed Jenkins is running under user jenkins.
Step 2: Checked DNS resolution on Jenkins host
Inspected /etc/resolv.conf:
Found it uses systemd-resolved stub resolver (nameserver 127.0.0.53).
Used:
resolvectl status
Verified DNS servers assigned to network interfaces.
Step 3: Verified network connectivity and DNS from Jenkins user
Switched to Jenkins user:
sudo su - jenkins
(Failed due to sudo password restrictions, switched user context another way)
From Jenkins user shell:
ping -c 2 github.com
Confirmed successful ping (DNS resolution + connectivity OK).
Ran:
git ls-remote https://github.com/rahul-devops-0107/Shared-Libraries.git
Confirmed GitHub repository is accessible and returns correct refs.
Step 4: Summary and recommendations
Problem was DNS resolution failure inside Jenkins runtime environment.
Verified system DNS is working properly, and Jenkins user has network access.
Suggest:
Restart Jenkins service to clear any caching issues.
sudo systemctl restart jenkins
Rerun pipeline job after Jenkins restart.
For Vagrant setups, ensure DNS configuration is persistent.
Commands Summary
# Check Jenkins process
ps aux | grep jenkins

# Check DNS config
cat /etc/resolv.conf
resolvectl status

# Switch to Jenkins user (if sudo permitted)
sudo su - jenkins

# Test connectivity and Git access
ping -c 2 github.com
git ls-remote https://github.com/rahul-devops-0107/Shared-Libraries.git

# Restart Jenkins
sudo systemctl restart jenkins