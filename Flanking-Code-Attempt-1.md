This would be in army

private void OnCollisionEnter2D(Collision2D other)
    {
        if (IsEnemy(other))
        {
            armyInteract = other.transform.GetComponent<Army>();
            armyInteract.adjacentArmies++;
        }
    }

    private void OnCollisionExit2D(Collision2D other)
    {
        if (IsEnemy(other))
        {
            armyInteract.adjacentArmies--;
        }
    }

    void OnCollisionStay2D(Collision2D other)
    {
        if (IsEnemy(other))
        {
            attTimr -= Time.deltaTime;
            if (attTimr < 0)
            {
                Battle();
            }
        }
    }


And in Battle:         
        Debug.Log(name + (armyInteract.adjacentArmies > 1));
        if (armyInteract.adjacentArmies > 1) 
        { 
            soldNum -= (int)(dmg * (1.5f)); 
        }