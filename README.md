# Robot Trader: Automated Trading with Reinforcement Learning (PPO)

An automated trading robot. Its main job is to analyze market data and trade,
using models trained with the PPO (Proximal Policy Optimization) reinforcement
learning algorithm.

## How It Works

1. **Market data:** price data is prepared as input for the models.
2. **Training:** PPO agents learn a trading policy from historical data.
3. **Decision:** the models produce Buy, Sell or Hold actions.
4. **Ensemble:** signals from more than one model can be combined, so that a
   position is opened or reversed only when the models agree.
5. **Trade management:** positions are opened and closed according to these
   signals and money management rules.

## Evaluation

Models are assessed with backtests, including data not used in training
(out-of-sample), and with forward testing.

## Notifications

As a secondary feature, the robot can send email alerts about its activity
to me, using the Gmail API with my own Gmail account.

The source code and trained models are private and are not included here.

## Disclaimer

This is a personal project. It is not financial advice, and it is not offered
as a service to others. Trading involves a risk of loss.

## Privacy Policy

- The app only requests permission to send email (`gmail.send`).
- It does not read, modify or delete anything in the mailbox.
- Login credentials and tokens are stored only on computers and servers that I control.
- No data is sold or shared with third parties. Email content is sent only
  through Google, to the recipients I choose.
- Access can be revoked at any time from the Google Account settings.

## Contact

arash2113@gmail.com
