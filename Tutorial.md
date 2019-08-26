# Create __Remote Repository__

1. Log into your preferred git hosting service.(_github is used as example_)

2. Create a __new repository__.

3. Give it your preferred name.

![create-new-repo-settings](https://res.cloudinary.com/nebula-cloud/image/upload/v1566821928/github_cp_template/txwgkl61ssoirewdri0g.png)

4. Click on `create repository`.

![new-repo-init-screen](https://res.cloudinary.com/nebula-cloud/image/upload/v1566821930/github_cp_template/rfqpv0bd6y86mtlkit19.png)

# Run `install` script

```bash
# move to the cloned directory
cd <cloned_template_location>

# execute the install.sh with your new repository url
sh install https://github.com/username/repo_name.git
```

## Example Run

![example-run-gif](https://res.cloudinary.com/nebula-cloud/image/upload/v1566821925/github_cp_template/hszyg1dcxko3ngjdktno.gif)

__Note:__ you should see an initial commit in your local as well as remote repo.

![repo-push](https://res.cloudinary.com/nebula-cloud/image/upload/v1566822162/github_cp_template/mcy6vuxnniokgf92v4so.png)

# Use `alias`

The install script add __3__ new aliases to your _default shell config file_.

| alias  | purpose                      |
|--------|------------------------------|
| `csf`  | create new solution file     |
| `psf`  | push changes to remote repo  |
| `rmlf` | remove log files in tool dir |

## Example Run

![using-alias](https://res.cloudinary.com/nebula-cloud/image/upload/v1566823052/github_cp_template/cixyit3jskci8o7dfmuh.gif)

![output](https://res.cloudinary.com/nebula-cloud/image/upload/v1566823075/github_cp_template/ldgdcihbk5rrfpyvdp84.png)

__Note:__ remember to change _solution status_ from `PVT` to any in { `AC`, `TLE`, `WA`, `INC` }, `PVT` solutions are not committed by default.
