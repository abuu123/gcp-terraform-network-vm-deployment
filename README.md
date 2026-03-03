# gcp-terraform-network-vm-deployment
gcp-terraform-network-vm-deployment/
│
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── .gitignore
└── modules/
    └── instance/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf

       VPC: mynetwork (Auto Mode)
│
├── Firewall Rule:
│     - TCP 22 (SSH)
│     - TCP 80 (HTTP)
│     - TCP 3389 (RDP)
│     - ICMP
│
├── VM: mynet-vm-1 (us-east4-c)
└── VM: mynet-vm-2 (us-west1-b)

@$provider.tf
provider "google" {
  project = var.project_id
  region  = "us-east4"
}

📌 main.tf (Network + Firewall)

resource "google_compute_network" "mynetwork" {
  name                    = "mynetwork"
  auto_create_subnetworks = true
}

resource "google_compute_firewall" "mynetwork-allow-http-ssh-rdp-icmp" {
  name    = "mynetwork-allow-http-ssh-rdp-icmp"
  network = google_compute_network.mynetwork.self_link

  allow {
    protocol = "tcp"
    ports    = ["22", "80", "3389"]
  }

  allow {
    protocol = "icmp"
  }

  source_ranges = ["0.0.0.0/0"]
}

📌 VM Modules (modules/instance/main.tf)
resource "google_compute_instance" "vm_instance" {
  name         = var.instance_name
  zone         = var.instance_zone
  machine_type = var.instance_type

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network = var.instance_network
    access_config {}
  }
}

📌 Root Module VM Calls

module "mynet-vm-1" {
  source           = "./modules/instance"
  instance_name    = "mynet-vm-1"
  instance_zone    = "us-east4-c"
  instance_network = google_compute_network.mynetwork.self_link
}

module "mynet-vm-2" {
  source           = "./modules/instance"
  instance_name    = "mynet-vm-2"
  instance_zone    = "us-west1-b"
  instance_network = google_compute_network.mynetwork.self_link
}

🔎 Terraform Lifecycle Commands Used
terraform fmt
terraform init
terraform plan
terraform apply


