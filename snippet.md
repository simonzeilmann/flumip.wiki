service:

`sudo tee /etc/systemd/system/disable-offload.service << 'EOF'
[Unit]
Description=Disable NIC offloading (Hyper-V netvsc packet loss fix)
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -K eth0 tx off rx off tso off gso off gro off lro off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF`