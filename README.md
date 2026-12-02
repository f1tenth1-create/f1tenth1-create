sudo docker compose up
# within f1tenth_ws folder to launch containers configured in compose.yaml

sudo docker compose exec -it f1tenth-stack bash
# after launching the container, run this command above to get in




sudo docker compose down
# run this command to stop all containers in compose.yaml, (needs to be in the f1tenth_ws folder)

# within ~/f1tenth_ws/compose.yaml, two containers:
# 1) ros2router: ros2 network traffic routing over vpn (set network interface name=hnet0 to route through husarnet)
#	in filter.xml, set topic filter to be shared over the network
# 2) f1tenth-stack: this container just launches the workspace for f1tenth car (f1tenth_ws)
	# source f1tenth_ws/install/setup.bash


# within f1tenth-stack container
# run
python3 /f1tenth_ws/scripts/bag_recorder.py
# this spawns a process to execute ros2 bag record command to save output from onboard topics
# in bag_recorder.py script, set global variables:
# 1) directory
# 2) list of topics on car
