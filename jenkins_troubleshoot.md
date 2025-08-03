# Jenkins Slowness

occurs when vm is restarted and elastic ip is not assigned to vm.

the ip changes and jenkins tries to access old url and because of which it becomes slow.

# solution

cd /var/lib/jenkins ; vim jenkins.model.JenkinsLocationConfiguration.xml

change url to new one and save it

restart jenkins