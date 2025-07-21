Getting started section covers usage tips for TDC-X, how to set up development environment, how to create and deploy applications and where to find useful services and information.

Structure for getting started:
* [Installing, Accessing and Removing Applications](#installing-accessing-and-removing-applications)
* [Working With Portainer](#working-with-portainer)
* [gRPC Usage](#grpc-usage)
* [Networking](#networking)
* [Docker Authorization Limitations](#Docker Authorization Limitations)
* [FAQ](#FAQ)

# Installing, Accessing and Removing Applications
This section discusses the setup of applications on the TDC-X device. The TDC-X device has some predefined applications that can be downloaded and used in simple steps. Those applications include:

- `Grafana`
- `Influxdb`
- `Mariadb`
- `Mosquitto`
- `Nodered`
- `Portainer`
- `Postgresql`
- `Redis`

An example of installing `Portainer` will be provided.

## 1. Example: Setting Up Portainer

This section describes how to install, access and uninstall an application using the `Portainer` service as an example.

### 1.1. Installing Services

To set up Portainer, go to the [TDC-X Home Page](http://192.168.0.100/#/), then select the **System** tab on the left panel. Select **Applications**.

The **Applications** page lists services that can be installed to the TDC-X device by simply clicking on the **Install** button. To install Portainer, find the service in the given list and click **Install**.

_**NOTE:** To install the listed applications, make sure the TDC-X device is connected to a network._

![Installing Applications](https://github.com/user-attachments/assets/766a17f3-6b5d-4e2d-b156-f786013d1dbc)


The chosen service will be installed shortly. Once the download and installation is complete, the service will automatically be running. 

### 1.2. Accessing Services

To access the newly installed service, select the `Open` button. This will take you to the home page of the installed service. For example, [Portainer](https://192.168.0.100:9443/) is located on `https://192.168.0.100:9443/`.

![Portainer](https://github.com/user-attachments/assets/14b76b5b-f664-40f1-a5ac-067fcd3955d2)


_**NOTE**: Some services, like Portainer, require setting up a username and password before proceeding to the application itself._


### 1.3. Uninstalling Services

To uninstall an application from your device, select the **System** tab on the left panel. Select **Applications**. Select **Uninstall** for the application you want to remove and wait for the process to finish. This will remove the application and all user data on it from the device.

# Working With Portainer
In this section, working with Portainer is discussed. The section provides an insight into accessing the Portainer service after application installation, deploying images, and building a container for an image.

## 1. Accessing Portainer

Provided you have installed [Portainer](https://docs.portainer.io/) on the TDC-X device, it can be accessed on [this page](https://192.168.0.100:9443/). 

For help installing Portainer on your device, refer to [Installing, Accessing and Removing Applications](https://github.com/zagormiSICKAG/tdc-x-devs-docu-test/wiki/Installing,-Accessing-and-Removing-Applications).

## 2. Deploying an Image on Portainer

To be able to deploy an application on the TDC-X device, the application needs an environment it can run in. This environment is called an `image`. 

To upload an image, an image file is needed. There are multiple ways of obtaining an image. In this example, we build an application using the `docker build` command, and the image is saved using `docker save`.

```bash
docker build -t img-tag /path/to/dockerfile
docker save -o output.tar img-tag:latest
```

Replace the `tag`, `path/to/dockerfile` and `output` parameters accordingly.

After building the image, go to the [Portainer Dashboard](https://192.168.0.100:9443/#!/2/docker/dashboard) and select the `Images` option, or find the [Images](https://192.168.0.100:9443/#!/2/docker/images) option on the left panel.

The `.tar` file can be uploaded by selecting the **Import** option.

![Importing an Image](https://github.com/user-attachments/assets/b250e3bc-8404-4303-8815-f218cfd225a6)


Select a valid `.tar` file and give the image a fitting name. In this example, a `dio-grpc-app.tar` file was selected, and the image was named `dio-grpc`.

![Uploading an Image](https://github.com/user-attachments/assets/5d108700-c354-4872-a8b6-f20b06c88f9e)

Select **Upload** and wait for the image to be uploaded to your device. Once it is on the device, Portainer will show the image and Dockerfile details which specify the ID, size, creation date, build, environment, command and layers of the image. 

## 3. Building a Container for an Image

A container is needed for an image to run in. To provide a container to an imported image, go to the [Containers](https://192.168.0.100:9443/#!/2/docker/containers) tab on Portainer, where all current containers are listed.

![Containers](https://github.com/user-attachments/assets/0071528f-c777-43b3-a324-895a9d1a1365)

To add a container, select the option **Add container**. Provide a name for you container, and the image uploaded to Portainer in the last step.

![Setting Up a Container](https://github.com/user-attachments/assets/60e0e5a8-eada-4c07-8da1-5cc6ec7f8207)

One can also set the following parameters:

- Registry
- Always pull the image
- Create a container webhook
- Publish all exposed ports to random host ports
- Port Mapping
- Access control
- Auto Remove

You can also set **Advanced container settings**, which allows the user to set additional environment parameters like:

- Commands and logging
- Volumes
- Network
- Env
- Labels
- Restart policy
- Runtime and resources
- Capabilities

Once all options are set, select **Deploy the container**. The container will now start running. 

# gRPC Usage
This section provides insight into how to use the HAL Service gRPC API. Setting up `grpcurl`, server authorization, `gRPC Clicker` and accessing HAL services is discussed.

## 1. `grpcurl` Installation

The `grpcurl` utility provides a means to access gRPC services via shell command. It is used to send a request to the TDC-X device with the specified HAL service port. To get the latest version of the `grpcurl` utility, run the following line in the terminal:

```
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
```

To be able to access the utility, the `bin path` needs to be exported.

```
export PATH="$PATH:$(go env GOPATH)/bin"
```

To test `grpcurl` availability, use the following line:

```
grpcurl --version
```

## 2. Authentication

To access TDC-X' HAL Services, user authentication is needed. This is done by fetching an authentication token from the device. Use the `curl` command to authenticate the TDC-X user. See an example below.

```
curl -s -X POST http://{DEVICE_IP}/auth/login -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"username":"{USERNAME}","password":"{PASSWORD}","realm":"{REALM}"}'
```

Replace the `{DEVICE_IP}`, `{USERNAME}`, `{PASSWORD}` and `{REALM}` with your actual values. For example, if the values of the listed variables are the following:

- `{DEVICE_IP}`:`192.168.0.100`
- `{USERNAME}`:`admin`
- `{PASSWORD}`:`password123`
- `{REALM}`:`admin`,

The `curl` command will be the following:

```
curl -s -X POST http://192.168.0.100/auth/login -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"username":"admin","password":"password123","realm":"admin"}'
```

This will return a token response from the server which will be used for further authentication. 

_*NOTE:* To export the value of your token, you can install a service like `jq`. See the example of exporting a token with `jq` below._

```
export CC_TOKEN=$(curl -s -X POST http://{DEVICE_IP}/auth/login -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"username":"{USERNAME}","password":"{PASSWORD}","realm":"{REALM}"}' | jq -r '.token')
```

_**NOTE**: The token is reset after its expiration time is out, and after each reboot of the device._

Below you can find a Node-RED application that fetches the authentication token from your TDC-X. Replace the `inject` values with your own username and password, and change the `send-request` URL server if necessary.

[Download Example Code](https://github.com/SICKAG/sick_tdc-x-developers-documentation/blob/main/interface-examples/node-red/fetch-auth-token.json)
## 3. Working with `grpcurl`

To send gRPC requests to the TDC-X device, an authentication token is needed which is added to the gRPC curl. In other words, each call to the server needs to be authenticated. This is done by adding a header to the `grpcurl` command.

In the following examples, the `{DEVICE_IP}` and `{GRPC_SERVER_PORT}` will be set to `192.168.0.100` and `8081` respectively. The HAL Service port is set to `8081` by default, but can be configured in the **System Server Settings**.

To list all HAL services via the server reflection, use the following command:

```
grpcurl -H 'Authorization: Bearer {token}' -plaintext {DEVICE_IP}:{GRPC_SERVER_PORT} list
```

See the example below:

```
grpcurl -H 'Authorization: Bearer {token}' -plaintext 192.168.0.100:8081 list
grpc.reflection.v1.ServerReflection
grpc.reflection.v1alpha.ServerReflection
hal.analogin.AnalogIN
hal.boardsupport.BoardSupport
hal.can.Can
hal.digitalio.DigitalIO
hal.gnss.Gnss
hal.imu.Imu
hal.ledcontrol.LedControl
hal.serial.Serial
hal.temperaturesensor.TemperatureSensor
hal.wpan.WPAN
```

To list all functionalities of a single service, the following command is used:

```
grpcurl -H 'Authorization: Bearer {token}' -plaintext {DEVICE_IP}:{GRPC_SERVER_PORT} list {PACKAGE}.{SERVICE}
```

For example, we want to list all functionalities of the `AnalogIN` service from the `hal.analogin` package. This is done the following way:

```
grpcurl -H 'Authorization: Bearer {token}' -plaintext 192.168.0.100:8081 list hal.analogin.AnalogIN
hal.analogin.AnalogIN.Attach
hal.analogin.AnalogIN.ListDevices
hal.analogin.AnalogIN.Read
hal.analogin.AnalogIN.SetMeasureMode
```

The utility can also be used to access the listed services. For example, one can list all Analog Input devices using the following command:

```
grpcurl -emit-defaults -H 'Authorization: Bearer {token}' -plaintext 192.168.0.100:8081 hal.analogin.AnalogIN.ListDevices
{
  "devices": [
    {
      "name": "AI_A",
      "mode": "Voltage"
    },
    {
      "name": "AI_C",
      "mode": "Voltage"
    },
    {
      "name": "AI_B",
      "mode": "Voltage"
    }
  ]
}
```

To read a specific value, the following command can be used:

```
grpcurl -emit-defaults -H 'Authorization: Bearer {token}' -plaintext -d '{"name":"AIN_A"}' 192.168.0.100:8081 hal.analogin.AnalogIN.Read
{
  "adcRaw": 3,
  "converted": 0.007561375,
  "unit": "V"
}
```

To write to an Analog Input, use the following command:

```
grpcurl -emit-defaults -H 'Authorization: Bearer {token}' -plaintext -d '{"name":"AIN_A","mode":"Current"}' 192.168.0.100:8081 hal.analogin.AnalogIN.SetMeasureMode
{}
```

Reading the state of `AIN_A` now will yield the following result:

```
{
  "adcRaw": 3,
  "converted": 0.037806872,
  "unit": "mA"
}
```

## 4. gRPC Clicker

The `gRPC Clicker` extension is a VSCode extension which can be installed via the _Extensions Marketplace_. It is used to connect to a gRPC server and to request services from it. It has a Graphical User Interface to make it easier for the user to interact with the server.

### 4.1. Installing gRPC Clicker

To install gRPC Clicker, open VSCode and go to the **Extensions** tab. Search for _gRPC Clicker_. Click _Install_.

![gRPC Clicker Extension](https://github.com/user-attachments/assets/12a596a5-1237-4734-b5b1-dda512184445)
 
After installation, the tool should create a new tab which can be accessed. To add a new gRPC server, select the **plus** icon in the **Proto Groups** section. A **Proto schema assistant** will open.

The following parameters should be set up:

- `Name` - Name of your Proto Group
- `Address` - Device IP and gRPC server port
- `Custom flags` - Authorization header

For example, set the name to `grpc-tdc-x`, and the address and port to `192.168.0.100:8081`. Custom flags need to be set as authentication is needed to request services from the gRPC TDC-X server. The custom flag has the following strucure:

```
-H 'Authorization: Bearer TOKEN'
```

_**NOTE:** Make sure to generate an authentication token and paste it instead of the `TOKEN` value!_

The group is now set and can list all gRPC services currently available on your TDC-X device. 

![gRPC Clicker Connected to Server](https://github.com/user-attachments/assets/03c25ae8-b625-48d8-a673-81a80cad3852)

### 4.1. Working with gRPC Clicker

The gRPC Clicker extension fundamentally works the same way as the `grpcurl` utility does, but provides a GUI to the user for better service visualization and easier access. To list all AIN devices, for example, click on the `hal.analogin.AnalogIn` subgroup and expand it. The left panel is used for setting parameters that are needed for the request, like when reading or writing a value. The right panel returns the server result.

Select `ListDevices`, which doesn't require any input parameters. You can send the request by selecting the **Send** button, and a response will be generated on the right side of the screen, listing all available AIN devices.

![Listing All Analog In Devices with gRPC Clicker](https://github.com/user-attachments/assets/272f1e41-97f7-4ee9-8a30-ead31f43fda2)

To read the value from a device, select the `Read` subgroup and insert the name of the Analog Input to read on the left panel.

![Reading Value in gRPC Clicker](https://github.com/user-attachments/assets/605ae766-2509-48d8-a14b-ed24afd68ce5)

To write a value to a device, select `SetMeasureMode`. Set the `name` and `mode` variables to set the measure mode of the Analog Input device.

![Writing Value in gRPC Clicker](https://github.com/user-attachments/assets/f4acff31-1fed-4b48-ab8c-5fd426158a66)

This sets the AnalogIN measure mode, and reading the device's value now will show that the measure mode has been set to `Current`.

## 5. Accessing HAL Service from Unix Socket

For internal usage, the TDC-X has a Unix socket which allows accessing available HAL Services. It is used alongside a TCP endpoint like `grpcurl` and can be accessed only locally on the TDC-X device. Since the command isn't available on the TDC-X device natively, an image and container need to be created and uploaded to Portainer. An application can also be created to run the `grpcurl` command.

As an example, a simple Go application that prints a list of all HAL services available on the device is created.

_**NOTE**: You can also access the `grpcurl` command through a bash if your provided image has one installed, so an application isn't necessary. To that end, you can pick the desired image and omit the application, running the e.g. `/bin/bash` command._

### 5.1. HAL Socket Usage

The HAL socket on the TDC-X device works with a TCP endpoint like `grpcurl`, so the command is generally used in the same way. For example, listing all HAL service commands is done using the following line:

```bash
grpcurl -emit-defaults -plaintext -unix=true /run/hal/hal.sock list
```

Instead of a server address, `grpcurl` now uses the `-unix=true` argument and the path to the HAL socket. Since the HAL socket is run locally on the TDC-X device, no authentication form is required.

### 5.2. Application Implementation

The created Go application has a single function that simply lists all HAL services using the `grpcurl` command that has to be installed to our application environment, which is discussed in the following section.

```go
func main() {
	cmd := exec.Command("grpcurl", "-emit-defaults", "-plaintext", "-unix=true", "/run/hal/hal.sock", "list")

	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr

	fmt.Println("Running grpcurl command...")
	if err := cmd.Run(); err != nil {
		log.Fatalf("Error running grpcurl command: %v\n", err)
	}
}
```

This application uses the `exec` package to call `grpcurl`, emitting the defaults, printing in plaintext, and setting the `unix` variable to true. It then specifies the HAL socket path. The last part of the command is the service that will be run. The currently specified service is `list`, so all services will be listed.

The application will run the command after container deployment and stop the container. See the result in the logs.

### 5.3. Application Deployment

#### 5.3.1. Dockerfile

To deploy the application, a Go container should be created and deployed to the TDC-X. To that end, a `Dockerfile` is created. The file is shown below.

```dockerfile
FROM golang:1.23.1 AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y \
    bash \
    curl \
    bash \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN curl -L https://github.com/fullstorydev/grpcurl/releases/download/v1.9.1/grpcurl_1.9.1_linux_arm64.tar.gz -o grpcurl_1.9.1_linux_arm64.tar.gz && \
    tar -xvzf grpcurl_1.9.1_linux_arm64.tar.gz && \
    mv grpcurl /usr/local/bin/ && \
    rm grpcurl_1.9.1_linux_arm64.tar.gz

COPY go.mod ./
RUN go mod download

COPY . .

ENV GOOS=linux
ENV GOARCH=arm64

RUN go build -o grp main.go

FROM alpine:latest
WORKDIR /app

ENV PATH="/usr/local/bin:${PATH}"

COPY --from=builder /app/grp .
COPY --from=builder /usr/local/bin/grpcurl /usr/local/bin/

CMD ["./grp"]
```

Open a terminal and paste the following commands:

```bash
docker build -t grpcurl-container .
docker save -o grpcurl-container.tar grpcurl-container:latest
```

This will build the docker container and save the application as a `.tar` file which can be used for Portainer upload.

#### 5.3.2. Dockerfile Breakdown

The build Docker image used in this example is `golang:1.23.1`. The file sets the working directory to `/app`, before running an update and installing neccessary dependencies.

```dockerfile
FROM golang:1.23.1 AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y \
    bash \
    curl \
    bash \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*
```

The application now has to install the `grpcurl` command, which uses said dependencies. It uses a `curl` command to fetch the needed file from a URL, unzips the `grpcurl aarch64` file, moving the service to the `/usr/local/bin` directory, and removing the `.tar.gz`.

```dockerfile
RUN curl -L https://github.com/fullstorydev/grpcurl/releases/download/v1.9.1/grpcurl_1.9.1_linux_arm64.tar.gz -o grpcurl_1.9.1_linux_arm64.tar.gz && \
    tar -xvzf grpcurl_1.9.1_linux_arm64.tar.gz && \
    mv grpcurl /usr/local/bin/ && \
    rm grpcurl_1.9.1_linux_arm64.tar.gz
```

The application then copies the Go `.mod` file, downloads dependencies and sets a proper environment, building the application. 

```dockerfile
COPY go.mod ./
RUN go mod download

COPY . .

ENV GOOS=linux
ENV GOARCH=arm64

RUN go build -o grp main.go
```

Lastly, the Dockerfile specifies a runtime image. The image is set to the latest alpine Linux version. The working directory is once again set as `/app`, the `ENV PATH` for the `grpcurl` service is set, and the `grpcurl` and Go files are copied to the alpine Linux. The application runs the Go file.

```dockerfile
FROM alpine:latest
WORKDIR /app

ENV PATH="/usr/local/bin:${PATH}"

COPY --from=builder /app/grp .
COPY --from=builder /usr/local/bin/grpcurl /usr/local/bin/

CMD ["./grp"]
```

#### 1.2.3. Deploying to Portainer

To deploy the application to the TDC-X device, [Portainer](https://192.168.0.100:9443/) can be used. To see instructions on the process, refer to [Working with Portainer](/getting-started/working-with-portainer). As soon as the image and container are set up, the application starts running.

_**NOTE:** Additional parameters need to be set for successful running of the application._

While setting up a container, make sure to bind the following **Volume**:

`/run/hal/hal.sock` : `/run/hal/hal.sock`

This will enable the container to access the HAL socket on the TDC-X device.

Download the example code from the link below: 

[Download Example Code](https://github.com/SICKAG/sick_tdc-x-developers-documentation/raw/main/interface-examples/go/grpcurl-hal-sock.zip)

# Networking
## 1. How to Setup DHCP or Static IP

Most industrial computers come with predefined networking settings.

TDC-X comes with two predefined interfaces, `eth1` and `eth2`. While `eth2` and `WLAN` have their default settings set as `DHCP`, 
the `eth1` interface is set up as `Static` with default network settings:

```cfg
IP address: 192.168.0.100
Subnet mask: 255.255.255.0
Default gateway: 0.0.0.0
```

### 1.1. Interfaces

Network consists of three default interfaces labeled as:

 - Ethernet 1 - `eth1`
 - Ethernet 2 - `eth2`
 - WLAN       - `wlan0`

![Networking interfaces](https://github.com/user-attachments/assets/acb91ec3-5840-429c-b753-07521083fede)

Interfaces mode can be `Static` or `DHCP`.

Every inteface has fallback modes that can be set.

See: [DHCP section](#13-dhcp) 


### 1.2. Static Mode

To change the IP address of a device, change the corresponding values in the shown fields and click apply:

![Networking static mode](https://github.com/user-attachments/assets/fe301820-6f43-44c7-9218-8bb9fabd4621)

--- 

For example, if the IP pool of your router’s DHCP server is `192.168.0.2` - `192.168.0.254`​, you should enter an IP address within this range, like `192.168.0.75`.

![Networking change IP address](https://github.com/user-attachments/assets/9e006821-0d37-4714-af65-35b38170201d)

Note: <b>The IP address of a device is now changed, and the adapter settings on your local PC must be changed accordingly.</b>

### 1.3. DHCP

To change default `static` mode to `DHCP`, click in the field  `Addressing mode` and change option from static to DHCP.

![Networking change mode](https://github.com/user-attachments/assets/8d68e23d-3f6f-4345-900b-96db61298cae)

When DHCP is selected, every interface has a fallback mode that can be a static IP address or repeated DHCP.

The device will try to get interface networking data from the available DHCP server.

In case DHCP data is not available, the device will set its interface networking data to a statically defined IP address.

![Networking dhcp mode](https://github.com/user-attachments/assets/b52ab298-c899-41ed-adf2-b9c67fdee64c)

Note: <b>The IP address of a device is now changed, and the adapter settings on your local PC must be changed accordingly.</b>

## 2. WLAN Connectivity

In this section, wireless network interface is discussed.

![Wireless network interface](https://github.com/user-attachments/assets/ac476720-b9b9-4018-b1c7-38cd6e790477)

Note: <b>In order to enable wireless network interface country code must be set.</b>

### 2.1. Add New Wireless Network

Make sure WLAN interface is enabled, then click on a plus button to add a new network connection.

Enter network credentials and confirm.

![Wireless add new connection](https://github.com/user-attachments/assets/8f2c8c85-888c-4f23-92f8-88871bfc121f)

When new network is connected, status will be "Connected".

![Wireless add connection status](https://github.com/user-attachments/assets/254e1a64-960c-4ef1-9afe-d48cf8828b9f)

## 3. Gateway Priority

Gateway priority card shows list of available interfaces and current gateway priority order.

![Gateway priority](https://github.com/user-attachments/assets/62c25993-6f01-48c1-8b4e-03ddeb18e8f3)

To change the priority, select only one interface item and reorder the selected item.

When order is set, confirm by clicking apply.

Note: <b>When no gateway is set for the current interface in the `Interfaces` menu, the defined order for this interface is not taken into account.</b>

![Gateway priority - change order](https://github.com/user-attachments/assets/186abc0f-451c-46b1-94d9-f5599bbf8530)

### 3.1. DNS

The currently used DNS servers list shows a combination of user-defined DNS servers and all DHCP predefined server lists.

The user-defined DNS server list takes precedence.

Creation order of user defined DNS servers defines the priority of used DNS servers.

![Gateway - DNS](https://github.com/user-attachments/assets/73681057-f6a0-477d-87e7-92e317464d03)

## 4. Modem Connectivity

Modem and modem connection must be enabled.
When modem connection is disabled, modem can be used for sending and receiving SMS data.

To establish a modem internet connection, APN profile data must be set.

APN (Access Point Name of your current provider) is a mandatory value and must be set.

Depending on your provider, username and/or password are not required.

The dial string field is used in some special cases where modem initialization is required by the carrier.

![Modem connectivity](https://github.com/user-attachments/assets/5296176b-f270-4e37-b543-5cb58e173914)

Note: <b>In case where multiple interfaces are utilized and the modem interface has internet access, DNS priority must be set accordingly.</b>

## 5. Configuration of Firewall Rules

Firewall section enables you to set all interfaces as private or public.

Public interfaces can be accessed from the Internet.

![Firewall](https://github.com/user-attachments/assets/c0b0f23f-708b-4407-82d3-6bb541651416)

# Docker Authorization Limitations

<html>
<body>
<!--StartFragment--><!-- x-tinymce/html --><h2>Overview</h2><p>This policy enforces security and compliance for Docker containers by restricting privileged operations, sensitive mounts, device access, and other risky configurations. It is implemented as an OPA (Open Policy Agent) policy for Docker authorization.</p><hr><h2>Policy Segments</h2><h3>1. Privileged Containers</h3><p><strong>Description:</strong><br>Running containers in privileged mode is denied.</p><p><strong>Allowed:</strong></p><ul><li><code>HostConfig.Privileged: false</code> (or omitted)</li></ul><p><strong>Denied:</strong></p><ul><li><code>HostConfig.Privileged: true</code></li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "Privileged": false }   // Allowed
"HostConfig": { "Privileged": true }    // Denied
</code></pre><hr><h3>2. Dangerous Capabilities</h3><p><strong>Description:</strong><br>Adding dangerous Linux capabilities is denied.</p><p><strong>Denied Capabilities:</strong></p><ul><li><code>all</code>, <code>audit_control</code>, <code>sys_admin</code>, <code>sys_module</code>, <code>sys_ptrace</code>, <code>syslog</code>, <code>dac_read_search</code>, <code>dac_override</code></li></ul><p><strong>Allowed:</strong></p><ul><li>Only non-dangerous capabilities.</li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "CapAdd": ["NET_ADMIN"] }      // Allowed
"HostConfig": { "CapAdd": ["SYS_ADMIN"] }      // Denied
</code></pre><hr><h3>3. Host Namespaces</h3><p><strong>Description:</strong><br>Using host namespaces is denied.</p><p><strong>Denied:</strong></p><ul><li><code>UsernsMode: "host"</code></li><li><code>PidMode: "host"</code></li><li><code>UTSMode: "host"</code></li><li><code>CgroupnsMode: "host"</code></li><li><code>IPCMode: "host"</code></li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "UsernsMode": "host" }   // Denied
"HostConfig": { "PidMode": "host" }      // Denied
</code></pre><hr><h3>4. Publishing All Ports</h3><p><strong>Description:</strong><br>Publishing all ports is denied.</p><p><strong>Denied:</strong></p><ul><li><code>PublishAllPorts: true</code></li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "PublishAllPorts": true }   // Denied
</code></pre><hr><h3>5. Security Options</h3><p><strong>Description:</strong><br>Unconfined seccomp, AppArmor, or disabled SELinux labeling is denied.</p><p><strong>Denied:</strong></p><ul><li><code>seccomp=unconfined</code></li><li><code>apparmor=unconfined</code></li><li><code>label:disable</code></li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "SecurityOpt": ["seccomp=unconfined"] }   // Denied
</code></pre><hr><h3>6. Sensitive Sysctls</h3><p><strong>Description:</strong><br>Setting sensitive sysctls is denied.</p><p><strong>Denied:</strong></p><ul><li><code>kernel.core_pattern</code></li><li>Any sysctl starting with <code>net.</code></li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": { "Sysctls": { "kernel.core_pattern": "..." } }   // Denied
"HostConfig": { "Sysctls": { "net.ipv4.ip_forward": "1" } }     // Denied
</code></pre><hr><h3>7. Bind Mounts</h3><p><strong>Description:</strong><br>Mounting sensitive host paths is restricted. Only specific paths are allowed, and some only as read-only.</p><p><strong>Allowed Bind Paths:</strong></p><ul><li><code>/datafs/operator</code></li><li><code>/var/run/cc</code>, <code>/run/cc</code></li><li><code>/var/run/hal</code>, <code>/run/hal</code></li><li><code>/var/run/docker.sock</code></li><li><code>/var/volatile/tdcx</code></li><li><code>/etc/tdcx</code></li><li><code>/etc/os-release</code></li><li><code>/media</code></li><li><code>/datafs/tdc-engine</code></li><li><code>/etc/machine-id</code></li><li><code>/run/log/journal</code></li><li><code>/usr/lib/os-release</code></li><li><code>/dev/mmcblk1</code>, <code>/dev/mmcblk1p*</code></li></ul><p><strong>Allowed Read-Only Bind Paths:</strong></p><ul><li><code>/etc/tdcx</code></li><li><code>/etc/os-release</code></li><li><code>/etc/machine-id</code></li><li><code>/run/log/journal</code></li><li><code>/usr/lib/os-release</code></li></ul><p><strong>Denied:</strong></p><ul><li>Bind mounts outside the above paths.</li><li>Bind mounts to allowed read-only paths as writable.</li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"BindMounts": [
    { "Source": "/etc/tdcx", "ReadOnly": true }    // Allowed
    { "Source": "/etc/tdcx", "ReadOnly": false }   // Denied
    { "Source": "/root", "ReadOnly": true }        // Denied
]
</code></pre><hr><h3>8. Device Access</h3><p><strong>Description:</strong><br>Access to host devices is restricted.</p><p><strong>Allowed Devices:</strong></p><ul><li><code>/dev/serial/by-id/tdcx-serial</code></li><li><code>/dev/mmcblk1</code>, <code>/dev/mmcblk1p*</code></li></ul><p><strong>Denied:</strong></p><ul><li>Any device not matching the above.</li><li>Any use of <code>DeviceCgroupRules</code> or <code>DeviceRequests</code>.</li></ul><p><strong>Example:</strong></p><pre><code class="language-json">"HostConfig": {
    "Devices": [{ "PathOnHost": "/dev/serial/by-id/tdcx-serial" }]   // Allowed
    "Devices": [{ "PathOnHost": "/dev/sda" }]                        // Denied
    "DeviceCgroupRules": ["<span style="color: #2d9568;">c 42:* rmw"</span>]                              // Denied
    "DeviceRequests": [{ ... }]                                      // Denied
}
</code></pre><hr><h3>9. Copying Content Into Containers</h3><p><strong>Description:</strong><br>Copying content from the host into containers using the archive API is denied.</p><p><strong>Denied:</strong></p><ul><li>PUT requests to <code>/containers/{id}/archive</code></li></ul><hr><h3>10. Volume Creation</h3><p><strong>Description:</strong><br>Volume creation is subject to the same bind mount restrictions as containers.</p><p><strong>Denied:</strong></p><ul><li>Bind mounts into non-whitelisted or non-read-only sensitive paths.</li></ul><hr><h2>Decision Logic</h2><ul><li>If any deny rule matches, the request is denied and a reason is logged.</li><li>If no deny rules match, the request is allowed.</li></ul><hr><h2>Summary Table</h2>

# FAQ

<html>
<body>
<!--StartFragment--><!-- x-tinymce/html --><p><br></p>
Q | In some cases my docker container does not start. Looking at logs following error messages can be seen: Failed to allocate and map portaddress already in useError starting userland proxy
-- | --
A | Ensure that no other Docker containers are using the same port.If no conflicts are found, the issue may be related to a known Docker Engine issue .Restarting the device should resolve the problem and allow the container to start normally
  |  
Q | I've made changes to TDC-X SSH work environment and now I have troubles working with it.
A | To reset SSH workspace issue an operation 'container-reset-userworkspace' via REST API /api/v1/system/administration/operationMake sure to confirm the operation with  /api/v1/system/administration/operation/confirm.Access the Control Center API UI via page Resources → Documentation → Control Center
  |  
Q | I've made changes to AppEngine either by deploying apps or manipulating its variables and now I have troubles working with it.
A | To reset AppEngine issue an operation 'container-reset-appengine' via REST API /api/v1/system/administration/operationMake sure to confirm the operation with  /api/v1/system/administration/operation/confirm.Access the Control Center API UI via page Resources → Documentation → Control Center
  |  
Q | After updating to TDC-X FW 1.4.0 its no longer possible to reach IO-Link REST API on host port 9000 from inside of container
A | From version 1.4.0 IO-Link API is available on localhost endpoint 127.0.0.1:19005. If your container is using network=host then this API is reachable via 127.0.0.1:19005. If your container is using a bridge network, then add a parameter --add-host ("extra_host" in docker compose) "host.docker.internal:host-gateway". This way, IO-Link API will be reachable on endpoint host.docker.internal:19005
  |  
Q | After updating to TDC-X FW 1.4.0 I cannot deploy my docker applications anymore. Error mentions "authorization denied by plugin"
A | From version 1.4.0 Docker API authorization is activated which enforces a policy for every docker API operation. For more info about that policy see this.

<!--EndFragment-->
</body>
</html>Q
