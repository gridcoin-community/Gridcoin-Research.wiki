Plan A – CPID Assignment System (CAS)


Required Conditions:

    • Users wallet must be fully synced and not out of sync/out of sync by age
    • Users must be willing to trust that the Gridcoin client will not use account details beyond this scope
    • UI will be required for registrations; an RPC method can be created.

Components of the System:

    • UI interface for ease of beacon registrations
    • Registration system that completes the task
    • Neural nodes acceptance system ( cud be all nodes or just the masternodes)

CPID Registration UI:

    • Selection list for projects that CPID can be registered to
    • Status message section where error or success related information will be displayed
    • Email address/password entry text boxes
    • Send beacon button
    • Help button that can direct to gridcoin.us website for more indepth user help
    • Pop-up window or list with beacons that already exist for given CPID
    • Verify user has inputed all required information to proceed with call to ‘CPID Registration System’
    • List of project should be pulled from client_state.xml if it exists
    • Compare those projects to whitelisted projects
    • Place client_state.xml projects sorted on top first
    • If client_state.xml does not exist list all whitelisted projects

Beacon Registration System:

	Part 1:

    • Receive and parse data from UI call
    • MD5 the account details to make the account password hash

	Part 2:

    • Call lookup_acccount.php?email_address=email_address&passwd_hash=MD5HASH
    • Check response for <error> XML; If exists, end here and display the <error_msg> and call
    • Pull the <authenticator> XML to obtain the account_key for the users project account






	Part 3:

    • Make a one-time use registration hash for this registration
    • Call am_set_info.php?account_key=account_key&URL=registrationhash
    • Check for <error> XML; If exists, end here and display the <error_msg> and call
    • Check for <success/> XML; If exists we have verified success

	Part 4:

    • Call am_get_info.php?account_key=account_key
    • Check for <error> XML; If exists, end here and display the <error_msg> and call
    • Pull userid
    • Verify the <url> XML matches our hash we set.; If not end here and display error
    • If url matches of hash then success verified

	Part 5:

    • Call show_user.php?user_id=userid&format=xml
    • Check for <error> XML; If exists, end here and display the <error_msg> and call
    • Pull <cpid> XML

	Part 6:

    • Prepare and send CPID registration
    • Send the TX which contains External CPID, User ID, Hash, Project Name, GRC Address for payments.
    • If TX fails to send display error and call
    • Success

Neural CPID Registration Acceptance:

	Part 1:

    • Read TX data from vout
    • Check If CPID registration exists
    • If hash has not been already used then Accept as valid new CPID Registration
    • Else reject potential replay attack

	Part 2:

    • Call show_user.php?userid=user_id&format=xml
    • Check for <error> XML; If exists drop the TX as bad CPID Registration; end here
    • Accept the registration regardless of CPID.





Security Tasks:

    • Use HTTPS when possible
    • Don’t allow same HASH to be used again to prevent replay attack
    • More to come as I address more parts of this codes functionality.
