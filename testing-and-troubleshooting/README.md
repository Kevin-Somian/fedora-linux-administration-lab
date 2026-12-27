# Testing and Troubleshooting

Our health-check script identified a failed mcelog service. We used systemctl status mcelog --no-pager and lscpu to check why. The error identified an unsupported AMD processor family, not a compromise.

The cron schedule initially used sat2711-projects instead of sat2711-project. We corrected the path and manually verified the logging. Another error was caused by leaving the date out of the archive filename. We restored the archive to a separate directory and diff -rq returned no differences.

Remote SSH login, firewall persistence after reboot and the actual scheduled cron run were not independently verified.

[Original evidence](../screenshots/README.md)
