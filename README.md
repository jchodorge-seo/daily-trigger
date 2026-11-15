# daily-trigger

A scheduled GitHub Actions job that starts a daily task on a remote host over SSH.
The host, user and key are repository secrets; the key is limited to one forced command on the host.
