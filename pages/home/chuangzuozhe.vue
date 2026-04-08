<template>
	<view class="ip">
<!-- 		<cu-custom bgColor="bg-white" :isBack="false">
			<block slot="content">
				<image src="/static/logo.png" mode="" style="width:154rpx;height:50rpx;"></image>
			</block>
		</cu-custom> -->
		<view class="lists_box">
			<view class="lists" v-for="(item,index) in lists" :key="index" @click="util.urlTo('chuangzuozhe_kongjian?id='+item.id)">
				<view class="top ">
					<view class="flex align-center justify-between">
						<view class="left flex align-center">
							<image :src="item.avatar" mode=""></image>
							<view class="name">
								<view class="">{{item.name}}</view>
								<view class="hui">{{item.follow_num}}粉丝</view>
							</view>
						</view>
						<view class="right flex align-center justify-center" v-if="item.is_follow == 0" @click.stop="guanzhu(item.id,item.is_follow)">
							<image src="/static/guanzhu.png" mode=""></image>
							
							关注
						</view>
						<view class="right right2 flex align-center justify-center" v-if="item.is_follow == 1"  @click.stop="guanzhu(item.id,item.is_follow)">
							
							<image src="/static/guanzhu2.png" mode=""></image>
							已关注
						</view>
					</view>
					<view class="text">
						{{item.introduce}}
					</view>

				</view>
				<view class="img">
					<image :src="item.background_img" mode="widthFix"></image>
					<!-- <view class="num flex align-center justify-center">
						<u-icon name="heart" color="#9F9F9F" size="28" style="margin-right:15rpx;"></u-icon>
						134
					</view> -->
					<view class="name">{{item.introduce}}</view>
				</view>
			</view>
		</view>

	</view>
</template>

<script>
	export default {
		data() {
			return {
				page:1,
				last_page:1,
				lists:[]
			}
		},

		onShow() {
			this.lists = []
			this.page = 1
			this.getinit()
		},


		onReachBottom() {
			if(this.page < this.last_page){
				this.page += 1
				this.getinit()
			}
		},
		methods: {
			getinit(){
				this.util.request('ip_manager', {
					page:this.page
				}).then(res => {
					this.last_page = res.last_page
					this.lists = this.lists.concat(res.data)
				})
			},
			
			guanzhu(id,is_follow){
				this.util.request('ip_manager/follow', {
					id: id
				}).then(res => {
					this.lists = []
					this.page = 1
					this.getinit()
					if (is_follow == 0) {
						uni.showToast({
							icon: 'none',
							title: '关注成功'
						})
					} else {
						uni.showToast({
							icon: 'none',
							title: '成功取消关注'
						})
					}
				})
			}
		}
	}
</script>

<style lang="scss">
	.lists_box {
		padding: 20rpx;

		.lists {
			margin-bottom: 44rpx;
			background: #F9F9F9;
			box-shadow: 0px 24rpx 60rpx 0px rgba(0, 0, 0, 0.14000000059604645);
			border-radius: 30rpx;
			padding: 40rpx 30rpx;
			padding-bottom: 10rpx;

			.top {
				.text{
					font-size: 24rpx;
					font-family: PingFang SC-常规体, PingFang SC;
					font-weight: normal;
					color: #9F9F9F;
					margin-top:20rpx;
					line-height:36rpx;
					overflow: hidden;
					text-overflow: ellipsis;  /* 超出部分省略号 */
					word-break: break-all;  /* break-all(允许在单词内换行。) */  
					display: -webkit-box; /* 对象作为伸缩盒子模型显示 */
					-webkit-box-orient: vertical; /* 设置或检索伸缩盒对象的子元素的排列方式 */
					-webkit-line-clamp: 2; /* 显示的行数 */
			
				}
				.left {
					image {
						width: 88rpx;
						height: 88rpx;
						border-radius: 100%;
					}

					.name {
						font-size: 28rpx;
						font-family: PingFang SC-中黑体, PingFang SC;
						font-weight: 600;
						color: #444444;
						margin-left: 15rpx;
					}

					.hui {
						margin-top: 10rpx;
						font-size: 24rpx;
						font-family: PingFang SC-常规体, PingFang SC;
						font-weight: normal;
						color: #9F9F9F;
					}
				}

				.right {
					width: 138rpx;
					height: 48rpx;
					background: linear-gradient(315deg, #1E2127 0%, #3B3F47 100%);
					border-radius: 24rpx;
					font-size: 28rpx;
					font-family: PingFang SC-中黑体, PingFang SC;
					font-weight: 500;
					color: #FFFFFF;

					image {
						width: 32rpx;
						height: 32rpx;
						margin-right: 10rpx;
					}
				}
				.right2 {
					background: #B9B9B9;
				}
			}

			.img {
				margin-top: 25rpx;
				position: relative;

				image {
					width: 100%;
					height: 492rpx;
					border-radius: 30rpx;
				}

				.num {
					font-size: 28rpx;
					font-family: PingFang SC-常规体, PingFang SC;
					font-weight: normal;
					color: #9F9F9F;
					width: 118rpx;
					height: 54rpx;
					background: rgba(255, 255, 255, 0.8);
					border-radius: 10rpx;
					position: absolute;
					right: 32rpx;
					top: 32rpx;
				}

				.name {
					// position: absolute;
					// left: 32rpx;
					// bottom: 38rpx;
					font-size: 28rpx;
					font-family: PingFang SC-中粗体, PingFang SC;
					font-weight: 600;
					color: #444444;
					line-height: 39px;
				}

			}
		}
	}
</style>
