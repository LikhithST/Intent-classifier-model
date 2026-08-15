# Download the latest x86_64 binary
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64

# Make it executable
chmod +x ./kind

# Move to a system directory in your PATH
sudo mv ./kind /usr/local/bin/kind